It is possible to modify the way in which the different operations are carried out by extending the drivers types. For more information on operations see the ['Operations' section](https://github.com/ameksike/kswc/wiki/Operations).

```js
const srv = require('kswc');
```

define your own handler extending from 'srv.API.type.KsCs' which is the base class 
```js
class MyService extends srv.API.type.KsRest {

	constructor(payload = null) {
		super(payload);
	}

	async get(query = null) {
		const res = await super.get(query) || {};
		res.info = {
			subclass: 'MyService'
		};
		return res;
	}
}
```
In the previous example, the behavior of the get function is modified, which implements the type **'srv.API.type.KsRest'** which in turn extends from **'srv.API.type.KsCs'**. 

```js
srv.set({
	url: app.url(),
	end: '/api/person',
	driver: MyService
});

const data = await srv.get();
```