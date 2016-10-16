# Tips

## Prevent AuthComponent to use its own flash key "auth":
```php
$this->loadComponent('Auth', 
    ['flash' => ['key' => 'flash', 'element' => 'error']]);
```

Then your default layout can stay simple:
```html
<?= $this->Flash->render() ?>
```