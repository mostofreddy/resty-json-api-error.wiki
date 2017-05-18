

```php
$message = (new Message())
   ->append($error1)
   ->append($error2);

foreach ($message as $error) {
    echo $error;
}
```