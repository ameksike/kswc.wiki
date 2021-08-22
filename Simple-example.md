Example of how to obtain the result returned by an endpoint published in a REST API: 
```js
const srvAPI = require('ks-rest-client');

srvAPI.set({
    url: 'https://api.custom.com',
    end: '/api/person'
});

const list = await srvAPI.get();

for(let i of list){
	console.log('<<', i.name, " << ", i.dni);
}
```
Observe how the library is imported in general, then it is configured by specifying the url of the server or service provider, as well as the endpoint or path of the service on said server.


```js
const srvAPI = require('ks-rest-client');

srvAPI.set({
    url: 'https://api.custom.com',
    end: '/api/person'
});

const list = await srvAPI.list();

for(let i of list){
	console.log('<<', i.name, " << ", i.dni);
}

data = await srvAPI.select('82113031705'); 
data = await srvAPI.insert({ name: "Juan" });
data = await srvAPI.update({ name: "Lucy" }, '82113031705');    
data = await srvAPI.delete('82113031705');
```