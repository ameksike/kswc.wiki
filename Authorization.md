## Basic

```js
const srv = require('ks-rest-client');

srv.set({
    url: 'https://api.custom.com',
    end: '/api/person',
    key: 'MTYyOTQ5NjMxMDI0MDpkZGE5NjVjM2VmNDMwM2I4Njc2YzU4MDAwNjkzMjQ2NQ==',
});

data = await srv.list();
```

## OAuth

```js
    const srv = require('ks-rest-client');

    srv.set({
        url: 'http://localhost:3001',
        end: '/api/v2/credential/grant/list'
    });
    
    const token = await srv.connect({ oauth: {
        grant_type: 'client_credentials',
        client_id: '5d6fd52d1796bd41632099cb5444b7f6',
        client_secret: 'b4ffbdb0e2c9efb45d5963370c2381a5',
        url_access: 'http://localhost:3001/api/v2/access/token',
        scope: 'read write',
    }});

    data = await srv.list();
```


```js
    const srv = require('ks-rest-client');
    srv.set({
        url: 'http://localhost:3001',
        end: '/api/v2/credential/grant/list', 
        oauth: {
            grant_type: 'client_credentials',
            client_id: '5d6fd52d1796bd41632099cb5444b7f6',
            client_secret: 'b4ffbdb0e2c9efb45d5963370c2381a5',
            url_access: 'http://localhost:3001/api/v2/access/token',
            scope: 'read write',
        }
    });
    
    const token = await srv.connect();
    data = await srv.get();
```