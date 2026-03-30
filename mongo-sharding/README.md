# MongoDB Sharding Setup

## Запуск проекта

1. Запустите все контейнеры:
```bash
docker compose up -d
```

## Инициализация шардирования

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

### Шаг 2: Инициализация Shard1

```bash
docker compose exec -T shard1 mongosh --port 27018 --quiet <<EOF
rs.initiate({
  _id: "shard1",
  members: [
    { _id: 0, host: "shard1:27018" }
  ]
})
EOF
```

### Шаг 3: Инициализация Shard2

```bash
docker compose exec -T shard2 mongosh --port 27019 --quiet <<EOF
rs.initiate({
  _id: "shard2",
  members: [
    { _id: 0, host: "shard2:27019" }
  ]
})
EOF
```

### Шаг 4: Добавление шардов к кластеру

```bash
docker compose exec -T mongos_router1 mongosh --port 27020 --quiet <<EOF
sh.addShard("shard1/shard1:27018")
sh.addShard("shard2/shard2:27019")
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

## Доступ к API

После запуска и инициализации приложение будет доступно по адресу: http://localhost:8080
