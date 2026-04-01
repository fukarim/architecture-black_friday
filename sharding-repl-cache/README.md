# MongoDB Sharding с репликацией и Redis кешированием

Проект включает:
- MongoDB кластер с шардированием (2 шарда по 3 реплики)
- Config Server (3 реплики)
- Mongos Router (3 роутера)
- Redis Master-Slave для кеширования

## Запуск проекта

1. Запустите все контейнеры:
```bash
docker compose up -d
```

## Настройка репликации для каждого шарда

### Шаг 1: Инициализация Config Server

```bash
docker compose exec -T configSrv1 mongosh --port 27017 --quiet <<EOF
rs.initiate({
  _id: "config_server",
  configsvr: true,
  members: [
    { _id: 0, host: "configSrv1:27017" },
    { _id: 1, host: "configSrv2:27027" },
    { _id: 2, host: "configSrv3:27037" }
  ]
})
EOF
```

### Шаг 2: Инициализация replica set для Shard 1

```bash
docker compose exec -T shard1-1 mongosh --port 27018 --quiet <<EOF
rs.initiate({
  _id: "shard1",
  members: [
    { _id: 0, host: "shard1-1:27018" },
    { _id: 1, host: "shard1-2:27028" },
    { _id: 2, host: "shard1-3:27038" }
  ]
})
EOF
```

### Шаг 3: Инициализация replica set для Shard 2

```bash
docker compose exec -T shard2-1 mongosh --port 27019 --quiet <<EOF
rs.initiate({
  _id: "shard2",
  members: [
    { _id: 0, host: "shard2-1:27019" },
    { _id: 1, host: "shard2-2:27029" },
    { _id: 2, host: "shard2-3:27039" }
  ]
})
EOF
```

### Шаг 4: Добавление шардов с репликацией к кластеру

```bash
docker compose exec -T mongos_router1 mongosh --port 27020 --quiet <<EOF
sh.addShard("shard1/shard1-1:27018,shard1-2:27028,shard1-3:27038")
sh.addShard("shard2/shard2-1:27019,shard2-2:27029,shard2-3:27039")
EOF
```

### Шаг 5: Включение шардирования для базы данных

```bash
docker compose exec -T mongos_router1 mongosh --port 27020 --quiet <<EOF
sh.enableSharding("somedb")
EOF
```

### Шаг 6: Создание шардированной коллекции

```bash
docker compose exec -T mongos_router1 mongosh --port 27020 --quiet <<EOF
sh.shardCollection("somedb.helloDoc", { _id: "hashed" })
EOF
```

### Шаг 7: Вставка тестовых данных

```bash
docker compose exec -T mongos_router1 mongosh --port 27020 --quiet <<EOF
use somedb
for (let i = 0; i < 1000; i++) {
  db.helloDoc.insertOne({
    name: "Document " + i,
    value: Math.floor(Math.random() * 1000),
    timestamp: new Date()
  })
}
EOF
```

### Шаг 8: Создание коллекции и вставка тестовых данных для кэширового эндпоинта
```bash
docker compose exec -T mongos_router1 mongosh --port 27020 --quiet <<EOF
use somedb
sh.shardCollection("somedb.users", { _id: "hashed" })
for (let i = 0; i < 1000; i++) {
  db.users.insertOne({
    name: "User_" + i,
    age: Math.floor(Math.random() * 80) + 18
  })
}
EOF
```

## Доступ к API

После запуска и инициализации приложение будет доступно по адресу: http://localhost:8080

Эндпоинт с кэшом - http://localhost:8080/users/users