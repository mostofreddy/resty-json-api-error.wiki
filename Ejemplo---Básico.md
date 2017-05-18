# Ejemplo basíco

Para generar un mensaje simple basta con instanciar la clase Message y agregar el mensaje

```php
use Resty\JsonApiError\Message;

$message = new Message();
$message->add("Page not found", "Request => GET:http://localhost/dummy");

echo json_encode($message);
```

Respuesta

```bash
{
  "errors": [
    {
      "title": "Page not found",
      "details": "Request => GET:http://localhost/dummy"
    }
  ]
}
```

Como el método devuelve una intancia del error, es posible agregar mas información el error:

```php
use Resty\JsonApiError\Message;

$message = new Message();
$error = $message->add("Page not found", "Request => GET:http://localhost/dummy");
$error->setStatus(404)
    ->setId("uid-99999");

echo json_encode($message);
```

La respuesta en este caso sería:

```sh
{
  "errors": [
    {
      "title": "Page not found",
      "details": "Request => GET:http://localhost/dummy"
      "status": 404,
      "id": "uid-99999"
    }
  ]
}
```