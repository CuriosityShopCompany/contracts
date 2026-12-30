# Kafka-контракты сервиса заказов

## Формат сообщения

- **Key** — строковое представление `order_id` в UTF-8, например `42`.
- **Value** — JSON-объект в UTF-8.

Идентификаторы `order_id` и `pickup_point_id` — целые десятичные числа. В JSON и protobuf они передаются строками, например `"42"`.

| Поле          | Тип    | Значение                                                                                |
|---------------|--------|-----------------------------------------------------------------------------------------|
| `type`        | Строка | Точное имя события с учётом регистра. По нему консьюмер выбирает схему `payload`.       |
| `message_id`  | Строка | Уникальный идентификатор сообщения. При повторной отправке того же события сохраняется. |
| `occurred_at` | Строка | Время бизнес-события в UTC, в формате RFC 3339.                                         |
| `payload`     | Объект | Поля конкретного события, перечисленные в схемах и таблицах ниже.                       |

Все четыре поля обязательны. Общая схема описана в `../../proto/order/events/v1`. В Kafka отправляется её JSON-представление с именами полей в `snake_case`.

## Публикуем

| Топик             | `type`                  | Схема `payload`                                  | Получатель    | Условие публикации                           |
|-------------------|-------------------------|--------------------------------------------------|---------------|----------------------------------------------|
| `order.events.v1` | `PaymentSucceeded`      | `../../proto/order/events/v1`       | Логистика     | Подтверждение оплаты сохранено.              |
| `order.events.v1` | `ReleasePlaceRequested` | `../../proto/order/events/v1` | Пункты выдачи | Требуется освободить зарезервированное для заказа место. |

## Читаем

Сервис заказов читает `pickup.events.v1` в группе потребителей `orders-service`.

| Топик              | `type`                | Владелец схемы | Значение события                           | Обязательные поля `payload`  |
|--------------------|-----------------------|----------------|--------------------------------------------|------------------------------|
| `pickup.events.v1` | `PlaceReleased`       | Пункты выдачи  | Место для заказа в пункте выдачи освобождено. | `order_id`, `pickup_point_id` |
| `pickup.events.v1` | `OrderPickedUp`       | Пункты выдачи  | Заказ выдан клиенту.                       | `order_id`                   |
| `pickup.events.v1` | `OrderReadyForPickup` | Пункты выдачи  | Заказ в пункте выдачи и готов к выдаче.     | `order_id`                   |

## Примеры `Value`

### `PaymentSucceeded`

```json
{
  "type": "PaymentSucceeded",
  "message_id": "2234",
  "occurred_at": "2026-12-25T10:15:00Z",
  "payload": {
    "order_id": "42",
    "pickup_point_id": "56"
  }
}
```

### `ReleasePlaceRequested`

```json
{
  "type": "ReleasePlaceRequested",
  "message_id": "5234",
  "occurred_at": "2026-12-25T10:15:00Z",
  "payload": {
    "order_id": "79",
    "pickup_point_id": "3"
  }
}
```

### `PlaceReleased`

```json
{
  "type": "PlaceReleased",
  "message_id": "278645",
  "occurred_at": "2026-12-25T10:15:00Z",
  "payload": {
    "order_id": "365",
    "pickup_point_id": "87"
  }
}
```

### `OrderPickedUp`

```json
{
  "type": "OrderPickedUp",
  "message_id": "98",
  "occurred_at": "2026-12-25T10:15:00Z",
  "payload": {
    "order_id": "79"
  }
}
```

### `OrderReadyForPickup`

```json
{
  "type": "OrderReadyForPickup",
  "message_id": "372",
  "occurred_at": "2026-12-25T10:15:00Z",
  "payload": {
    "order_id": "221"
  }
}
```
