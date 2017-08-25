# API -  Clase Error

__namespace:__ Resty\JsonApiError\Error
 
### setTitle

Agrega título al error

```php
$error = (new Error())
    ->setTitle("Error 1");

// {
//   "errors": [
//     {
//       "title": "Error"
//     }
//   ]
// }
```

### setId

Agregar identificador único para este error

```php
$error = (new Error())
    ->setId("uid-XXX");

// {
//   "errors": [
//     {
//       "id": "uid-XXX"
//     }
//   ]
// }
```

### setLink

Agrega sección de links para el error. [Especificación objeto link](http://jsonapi.org/format/#document-links)

```php
$error = (new Error())
    ->setLink("http://www.dummy.com", "self", "get");
    // ->setLink("other", "update", "put")
    // ...
   
// {
//     "errors": [
//         {
//             "links":  {
//                 "self": {
//                      "link": "http://www.dummy.com",
//                      "method": "GET"
//                  }
//             }
//         }
//     ]
// }
```

## setStatus

Agrega código HTTP

```php
$error = (new Error())
    ->setStatus(200);

// {
//     "errors": [
//         {
//             "status":  200
//         }
//     ]
// }
```

### setCode

Agrega código único para el error

```php
$error = (new Error())
    ->setCode(123);

// {
//     "errors": [
//         {
//             "code":  123
//         }
//     ]
// }
```

### setDetails

Agrega un error mas detallado del error

```php
$error = (new Error())
    ->setDetails("Detalles del error");

// {
//     "errors": [
//         {
//             "details":  "Detalles del error"
//         }
//     ]
// }
```

### setSource

Agrega info del lugar donde se produjo el error

```php
$source = ['line' => '000', 'file' => '...'];
$error = (new Error())
    ->setSource($source);

// {
//     "errors": [
//         {
//             "source":  {
//                  "line": "000"
//                 "file": "..."
//             }
//         }
//     ]
// }
```

### setMeta

Agrega información no estandarizada

```php
$meta = ['other' => 'Non-standard message'];
$error = (new Error())
    ->setMeta($meta);

// {
//     "errors": [
//         {
//             "meta":  {
//                  "other": "Non-standard message"
//             }
//         }
//     ]
// }
```

### toArray

Trasnforma el objeto Error a Array

```php
$error = (new Error())
    ->setTitle("Custom error");

echo print_r($error->toArray(), true);
```

### set

Agrega un parámetro custom

```php
$error = (new Error())
    ->set("keyName", "value);

// {
//     "errors": [
//         {
//             "keyName": "value"
//         }
//     ]
// }
```