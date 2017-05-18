Para generar un mensaje con multiples errores se debe utilizar la clase Error

```php
use Resty\JsonApiError\Error;
use Resty\JsonApiError\Message;

$error1 = (new Error())
    ->setTitle("Error 1");

$error2 = (new Error())
    ->setTitle("Error 2");

$message = (new Message())
    ->append($error1)
    ->append($error2);

echo json_encode($message);
```

Respuesta:

```sh
{
  "errors": [
    {
      "title": "Error 1"
    },
    {
      "title": "Error 2"
    }
  ]
}
```