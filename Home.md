# Tips

## Prevent AuthComponent to use its own "auth" flash key 

only needed for older CakePHP 3.x versions:

```php
$this->loadComponent('Auth', 
    ['flash' => ['key' => 'flash', 'element' => 'error']]);
```

Then your default layout can stay simple:
```html
<?= $this->Flash->render() ?>
```