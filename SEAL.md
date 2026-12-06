# Настройка AutoUnseal в OpenBao через StaticKey

## Первичная установка сразу с AutoUnseal

### 1. Сгенерируйте ключ на хосте
```
openssl rand -base64 32
```

### 2. Добавьте блок seal "static" в конфиги нод

#### Вариант А: Через файл (рекомендуемый)
1. Положите сгенерированный ключ в файл рядом с сертификатами, например, в ./certs/unseal.key 
> **Важно:** Файл должен быть без лишних пробелов и переносов строк. \
> **Пример:** openssl rand -base64 32 | tr -d '\n' > ./certs/unseal.key
2. Добавьте в vault.hcl всех трёх нод блок seal "static":
```
seal "static" {
  current_key_id = "2026-12-key-1"
  current_key    = "file:///vault/certs/unseal.key"
}
(Убедитесь, что файл unseal.key внутри контейнера находится по пути /vault/certs/unseal.key и доступен для чтения пользователю openbao с UID 100).
```

#### Вариант Б: Через переменную окружения
1. В vault.hcl всех трёх нод пропишите:
```
seal "static" {
  current_key_id = "2026-12-key-1"
  current_key    = "env://BAO_STATIC_UNSEAL_KEY"
}
```

2. В docker-compose.yml добавьте переменную всем нодам:
```
environment:
  BAO_STATIC_UNSEAL_KEY: "ваш_сгенерированный_32_байтный_ключ"
```


### 3. Что изменится при первом запуске (bao operator init)
При инициализации на node1 OpenBao сгенерирует Recovery Keys вместо обычных Unseal Keys.
Кластер сразу распечатается сам (Sealed: false).
При добавлении node2 и node3 (через retry_join или bao operator raft join) они автоматически подтянут данные, распечатаются этим же статическим ключом и вольются в кластер без ручного ввода ключей.
При перезапуске любого контейнера нода будет подниматься сразу в состоянии Unsealed
