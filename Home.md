Routing
---

Your application routes should be defined in `app/config/routes.php`. The `Router` class supports `get`, `post`, `put`, `delete`, and `any` methods.

**Examples:**

```php
// Any HTTP verb allowed.
Router::any('/', 'HomeController:index');

// Only GET allowed.
Router::get('/', 'HomeController:show');

// Only POST allowed.
Router::post('/', 'HomeController:create');

// Only PUT allowed.
Router::put('/', 'HomeController:update');

// Only DELETE allowed.
Router::delete('/', 'HomeController:destroy');
```

View template engine
---

hook-framework support both [Handlebars](http://handlebarsjs.com/) and [Mustache](http://mustache.github.io/) syntax on its template engine. (thanks to [zordius/lightncandy](https://github.com/zordius/lightncandy))

- [View helpers](View-helpers)