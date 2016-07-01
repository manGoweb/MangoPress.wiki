
```php
// will load template theme/emails/hello.latte
$message = makeEmail('hello', [ 'name' => 'John Doe']);
sendEmail($message, 'you@example.com');
```