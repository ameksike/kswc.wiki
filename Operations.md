
The operations that can be performed with this library are those defined by the [REST](https://en.wikipedia.org/wiki/Representational_state_transfer) standard that is in tune with the implementation of the [CRUD](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete) design pattern, there are several frameworks that are designed for this purpose, such is the case of [KsMf](https://github.com/ameksike/ksmf/wiki). In general, the fundamental actions of a CRUD are those listed below:
 
```
-----------------------------------------------------
 METHOD | URL PATH             | CONTROLLER ACTION
-----------------------------------------------------
 GET      /prefix/resource        Controller::list
 GET      /prefix/resource/:id    Controller::select
 POST     /prefix/resource        Controller::insert
 PUT      /prefix/resource/:id    Controller::update
 PATCH    /prefix/resource/:id    Controller::update
 DELETE   /prefix/resource/:id    Controller::delete
 DELETE   /prefix/resource        Controller::clean
 -----------------------------------------------------
```

Consequently, with those expressed above, the main methods would be: 
```js
const srvAPI = require('ks-rest-client');

srvAPI.set({
    url: 'https://api.custom.com',
    end: '/api/person'
});
```
### Basic operations 
```js
const list = await srvAPI.list();
```

```js
data = await srvAPI.select('82113031705'); 
```

```js
data = await srvAPI.insert({ name: "Juan" });
```

```js
data = await srvAPI.update({ name: "Lucy" }, '82113031705');    
```

```js
data = await srvAPI.delete('82113031705');
```