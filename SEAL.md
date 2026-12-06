# Настройка AutoUnseal в OpenBao через StaticKey

## Первичная установка сразу с AutoUnseal

### 1. Сгенерируйте static ключ на хосте
```
openssl rand -base64 32 | tr -d '\n' > ./certs/unseal-v1.key
```

### 2. Добавьте блок seal "static" в конфиге каждой из нод

#### Вариант А: Через файл (рекомендуемый)
1. Положите сгенерированный ключ в файл рядом с сертификатами, например, в ./certs/unseal-v1.key 
> **Важно:** Файл должен быть без лишних пробелов и переносов строк. \
> **Пример:** openssl rand -base64 32 | tr -d '\n' > ./certs/unseal-v1.key
2. Добавьте в vault.hcl **всех трёх нод** блок seal "static":
```
seal "static" {
  current_key_id = "unseal-v1"
  current_key    = "file:///vault/certs/unseal-v1.key"
}
(Убедитесь, что файл unseal-v1.key внутри контейнера находится по пути /vault/certs/unseal-v1.key и доступен для чтения пользователю openbao с UID 100).
```
> **Важно:** Блок seal "static" на node1, node2 и node3 всегда должен быть на 100% идентичным (за исключением короткого переходного момента во время поочерёдной перезагрузки нод при ротации)

#### Вариант Б: Через переменную окружения
1. В vault.hcl всех трёх нод пропишите:
```
seal "static" {
  current_key_id = "unseal-v1"
  current_key    = "env://BAO_STATIC_UNSEAL_KEY"
}
```

2. В docker-compose.yml добавьте переменную всем нодам:
```
environment:
  BAO_STATIC_UNSEAL_KEY: "ваш_сгенерированный_32_байтный_ключ"
```


### 3. Результат
#### При первой инициализации кластера на node1 OpenBao сгенерирует Recovery Keys вместо обычных Unseal Keys.
docker exec -it vault-node1 bao operator init
```
Recovery Key 1: kudLq5
Recovery Key 2: mOw6hb
Recovery Key 3: 8GfpsR
Recovery Key 4: /2IAKT
Recovery Key 5: 18XEB9

Initial Root Token: s.qZWXM

Success! Vault is initialized

Recovery key initialized with 5 key shares and a key threshold of 3. Please
securely distribute the key shares printed above.
```
> **Важно** \
> Recovery Keys не могут расшифровать данные. Если вы потеряете сам статический ключ (current_key), прописанный в блоке seal "static", то даже при наличии всех Recovery Keys и Root Token восстановить данные из базы Raft или бэкапов будет невозможно

#### После инициализации кластер автоматически распечатается (Все три ноды)
docker exec -it vault-node1 bao status
```
Key                      Value
---                      -----
Seal Type                static
Recovery Seal Type       shamir
Initialized              true
Sealed                   false
Total Recovery Shares    5
Threshold                3
Version                  2.7.3
Commit Date              2026-11-19T20:06:41Z
Storage Type             raft
Cluster Name             vault-production
Cluster ID               c44a6811-d4bd-72cd-d935-045074a00953
HA Enabled               true
HA Cluster               https://vault1.192.168.87.55.nip.io:8201
HA Mode                  active
Active Since             2026-12-06T09:52:57.577909092Z
Raft Committed Index     34
Raft Applied Index       34
```
> **Важно** \
> **`Seal Type: static`** — включён автоматический ансил через статический ключ (ноды распечатываются сами при старте). \
> **`Recovery Seal Type: shamir`** — для экстренных операций (генерация нового Root-токена, смена ключей шифрования) вместо ключей ансила используются Recovery-ключи (схема Шамира: 3 из 5). \
> **`Sealed: false`** — хранилище расшифровано, нода активна и готова к работе.


#### При перезапуске любого контейнера нода будет подниматься сразу в состоянии Unsealed 
docker restart vault-node2
```
vault-node2
```
docker exec -it vault-node2 bao status
```
Key                      Value
---                      -----
Seal Type                static
Recovery Seal Type       shamir
Initialized              true
Sealed                   false
Total Recovery Shares    5
Threshold                3
Version                  2.7.3
Commit Date              2026-11-19T20:06:41Z
Storage Type             raft
Cluster Name             vault-production
Cluster ID               c44a6811-d4bd-72cd-d935-045074a00953
HA Enabled               true
HA Cluster               https://vault1.192.168.87.55.nip.io:8201
HA Mode                  standby
Active Node Address      https://vault1.192.168.87.55.nip.io:8200
Raft Committed Index     37
Raft Applied Index       37
```

## Смена Static Key 
### 1. Сгенерировать новый ключ
```
openssl rand -base64 32 | tr -d '\n' > ./certs/unseal-v2.key
```

### 2. Поочерёдно изменить блок seal "static" в конфиге каждой из нод
Старый ключ должен стать **previous_key** \
Новый ключ должен стать **current_key**
```
seal "static" {
  previous_key_id = "unseal-v1"
  previous_key    = "file:///vault/certs/unseal-v1.key"

  current_key_id  = "unseal-v2"
  current_key     = "file:///vault/certs/unseal-v2.key"
}
```

### 3. Поочерёдно перезагрузить каждую из нод
```
docker restart vault-node3
docker exec vault-node3 bao status

docker restart vault-node2
docker exec vault-node2 bao status

docker restart vault-node1
docker exec vault-node1 bao status
```
> **Важно!**
> **Перезапускайте ноды строго по одной, а не все одновременно!** \
> Для работы Raft-кластера из 3 нод необходим **кворум** (минимум 2 работающие ноды). Если перезагрузить все контейнеры сразу (например, через `docker compose restart`):
> 1. **Полный простой (Downtime):** кластер потеряет кворум и перестанет обслуживать все запросы приложений до момента запуска минимум двух нод.
> 2. **Риск ошибки при ротации:** если в новом конфиге или файле ключа допущена опечатка (неверный путь, права доступа или длина ключа), при поочерёдном перезапуске вы сразу увидите проблему на первой же ноде (`Sealed: true`), при этом кластер продолжит работать на оставшихся двух. При одновременном рестарте ляжет весь кластер целиком.
> 3. **Гонка при перешифровании:** при поэтапном перезапуске ведомых нод и затем лидера перешифрование корневого ключа в Raft выполняется предсказуемо одним активным лидером без лишних циклов перевыборов.

### 4. Поочерёдно изменить блок seal "static" в конфиге каждой из нод
Старый ключ должен быть удален **previous_key** \
Новый ключ должен остаться без изменений **current_key**
```
seal "static" {
  current_key_id  = "unseal-v2"
  current_key     = "file:///vault/certs/unseal-v2.key"
}
```

### 5. Поочерёдно перезагрузить каждую из нод
```
docker restart vault-node1
docker restart vault-node2
docker restart vault-node3
```
> **Важно!**
> **Перезапускайте ноды строго по одной, а не все одновременно!**

## Возврат к стандартной схеме Shamir
### 1. Поочерёдно изменить блок seal "static" в конфиге каждой из нод
```
seal "static" {
  disabled       = "true"
  current_key_id = "unseal-v2"
  current_key    = "file:///vault/certs/unseal-v2.key"
}
```
### 2. Перезагрузить одну ноду
```
docker restart vault-node3
```
### 3. Распечатать ноду с ключом -migrate используя 3 из 5 Recovery Key
```
docker exec -it vault-node3 bao operator unseal -migrate
```
### 4. Повторить для второй ноды

### 5. Последняя нода распечатывается стандартно без флага -migrate
```
docker exec -it vault-node1 bao operator unseal
```

### 6. Удалить блок static для всех нод
```
seal "static" {
  disabled       = "true"
  current_key_id = "unseal-v2"
  current_key    = "file:///vault/certs/unseal-v2.key"
}
```

### 7. Контрольная перезагрузка всех нод и их распечатка

## Переход со схемы Shamir на Static
### 1. Сгенерируйте static ключ на хосте
```
openssl rand -base64 32 | tr -d '\n' > ./certs/unseal-v3.key
```

### 2. Добавить блок seal "static" в конфиге каждой из нод
```
seal "static" {
  current_key_id = "unseal-v3"
  current_key    = "file:///vault/certs/unseal-v3.key"
}
```

### 3. Перезагрузить одну ноду
```
docker restart vault-node3
```

### 4. Распечатать ноду с ключом -migrate используя 3 из 5 Unseal Key
```
docker exec -it vault-node3 bao operator unseal -migrate
```

### 5. Повторить для второй ноды

### 6. Последняя нода распечатывается стандартно без флага -migrate
```
docker exec -it vault-node1 bao operator unseal
```

### 7. Контрольная перезагрузка всех нод с проверкой AutoUnseal
```
docker restart vault-node3
docker exec vault-node3 bao status

docker restart vault-node2
docker exec vault-node2 bao status

docker restart vault-node1
docker exec vault-node1 bao status
```
> **Важно!**
> **Перезапускайте ноды строго по одной, а не все одновременно!** \

## Памятка: Как работает флаг `-migrate` и почему он нужен не на всех нодах

При смене типа распечатки (`static` ↔ `shamir`) происходит **миграция криптографического барьера** (Barrier Seal Migration) — перешифрование главного ключа хранилища (Root/Master Key) под новый механизм защиты.

### 1. Что такое «барьер» и кто его перешифровывает
* **Барьер (Barrier)** — это криптографический слой между оперативной памятью OpenBao и диском (базой Raft). Все секреты, политики и токены проходят через него.
* В кластере из 3 нод база Raft общая. Перезаписать в ней метаданные барьера (сменить способ шифрования Master Key) может **только активный лидер (Active Node)** при наличии кворума (минимум 2 из 3 нод).

### 2. Когда флаг `-migrate` ОБЯЗАТЕЛЕН
Флаг `-migrate` говорит OpenBao: *«Я подтверждаю, что мы осознанно меняем тип защиты хранилища, перешифруй Master Key новым способом»*.

Он требуется до тех пор, пока **миграция барьера не завершится на уровне всего кластера (в базе Raft)**:
1. **На первой перезапущенной ноде** — всегда нужен `-migrate`, так как процесс миграции только запускается (`Seal Migration in Progress: true`).
2. **На второй ноде** — нужен `-migrate`, чтобы собрать кворум и завершить перешифрование барьера активным лидером.
3. **На третьей ноде (редкий случай)** — понадобится только если первые две перезапущенные ноды были ведомыми (`standby`), а активный лидер (`active`) перезапускался самым последним.

### 3. Когда флаг `-migrate` БОЛЬШЕ НЕ НУЖЕН
Как только активный лидер получил кворум ключей с флагом `-migrate`, он **сразу перешифровывает барьер в общей базе Raft** и реплицирует это изменение на остальные ноды.

С этого момента миграция на уровне кластера считается **завершённой**:
* Статус `Seal Migration in Progress` исчезает из вывода `bao status`.
* Оставшаяся (обычно третья) нода после перезагрузки видит, что барьер в базе Raft уже переведён на новый тип, поэтому она просто ждёт штатной распечатки **без флага `-migrate`** (`bao operator unseal`).
* Если по привычке передать ей `-migrate`, OpenBao выдаст ошибку (`cannot specify migrate when seal migration is not in progress`) — это не сбой, а подсказка, что миграция уже закончена и нужно ввести ключи обычной командой.
