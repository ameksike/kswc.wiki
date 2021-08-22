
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