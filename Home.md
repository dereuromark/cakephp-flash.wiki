# Tips

## Prevent AuthComponent to use it's own space:
```php
$this->loadComponent('Auth', 
    ['flash' => ['key' => 'flash', 'element' => 'error']]);
```
