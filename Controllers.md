Example of how to define and map a Controller.

**config/routes.php**

```php
Hook\Http\Router::mount('/', 'MyController');
```

**app/controllers/my_controller.php**

```php
class MyController {

    public static function mounted($path) {
        // Controller successfully mounted at $path
    }

    // GET /path
    function getIndex() {
        $this->render('index');
    }

    // POST /path/create
    function postCreate() {
        // create
        Router::redirect('/');
    }

    // PUT /path/update
    function putUpdate() {
        // update
        Router::redirect('/');
    }

    // DELETE /path
    function deleteIndex() {
        // delete
        Router::redirect('/');
    }
}
```
