Muchas veces es necesario serializar los mensajes de error para almacenarlos para su posterior analisis, la clase Message implementa las interfaces Serializable y JsonSerializable para este propósito.

### Serialización

```php
$title = "Error";
$detail = "Detalle del error";

$message = new Message();
$message->add($title, $detail);

$serializationString = $message->serialize();

$newMessage = new Message();
$newMessage->unserialize($serializationString);
```

### Serialización JSON

```php
$title = "Error";
$detail = "Detalle del error";

$message = new Message();
$message->add($title, $detail);

echo json_encode($message);
```