There are two ways to configure the library: 
* **constructor** method
* **set** method

```js
const srvAPI = require('ks-rest-client');
srvAPI.set({
    url: 'https://api.custom.com',
    end: '/api/person',
    key: 'MTYyOTQ5NjMxMDI0MDpkZGE5NjVjM2VmNDMwM2I4Njc2YzU4MDAwNjkzMjQ2NQ==',
});
const data = await srvAPI.get(); 
```

The set method returns a reference to the library itself, so it can be invoked in a nested way. 

```js
const srvAPI = require('ks-rest-client');
srvAPI.set({
    url: 'https://api.custom.com',
    end: '/api/person',
    key: 'MTYyOTQ5NjMxMDI0MDpkZGE5NjVjM2VmNDMwM2I4Njc2YzU4MDAwNjkzMjQ2NQ==',
})
const address = await srvAPI.set({ end: '/api/address' }).get(); 
const place = await srvAPI.set({ end: '/api/place' }).get(); 
```