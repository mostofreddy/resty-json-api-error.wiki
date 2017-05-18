### append

Agrega una instancia de la clase Error la mensaje

```php
$message = new Message();
    ->append($error1)
    ->append($error2);
```

### add

Genera un mensaje de error simple con un solo mensaje de error

```php
$message = (new Message())
    ->add("Title", "Details");
```

### toArray

Transforma el Objeto a Array

```php
$messageArrayFormat = (new Message())
    ->append(...)
    ->append(...)
    ->toArray();
```

### jsonSerialize

Serializa a JSON

```php
$message = (new Message())
    ->append(...);

$json = json_encode($message);
```

### count

Devuelve la cantidad de errores que tiene el mensaje

```php
$message = (new Message())
    ->append(...);

$errorCount = $message->count();
```

### serialize & unserialize

Serializa y deserializa el objeto

```php
$message = (new Message())
    ->append(...);

$string = $message->serialize();

$message2 = (new Message())
   ->unserialize($string);
```