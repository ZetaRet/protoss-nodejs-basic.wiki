## Localhost development  
Configure __hosts__ file if you have to __/etc/hosts__ and add your subdomain:  
```
127.0.0.1 localhost
127.0.0.1 my.nodewebsite.com.localhost
```

## Open terminal in the ProtoSS node.js server folder  
- ### Configure basic ProtoSS server  
- [x] Execute __node index.js__ and start the server.  

- ### Configure module `Subserver`  
- [ ] create or copy `stats.json` in `index.js` folder  
- [ ] check `modules\Subserver_stats.json`  
- [x] Execute __node index.js__ and start the subserver.  

- ### Configure `example.js`  
- [ ] check `Subserver` configuration  
- [x] Execute __node example.js__ and start the example.  

- ### Configure your own `application.js`  
- [ ] check `example.js` configuration  
- [ ] configure `stats.json` with the right server module, you might use your own implementation  
- [ ] server starts automatically, you might choose to stop it and execute different logic  
- [ ] several applications requiring the same `index.js` will load and share the same `stats.json` and therefor base server module  
- [ ] one application may create several different instances on different ports depending on implementation, sharing static properties with all other servers and applications pointing to the same folder  
- [x] Execute __node application.js__ and start your app.  

- ### Swap of `ports` in `applications`  
- [ ] starting new application based on server from the same folder will throw an error  
- [ ] in each of your applications sharing server folder `close` and `listen` the http server using your own port, you might choose to load it from a separate `.json`  
- [ ] use `htport: 0` in your `stats.json` to listen on __random__ port, or negative integer `htport: -1` to disable auto listen in `index.js`  
- [x] __code example:__  
```
var myport = 5000;
var protossche = require('./index.js');
protossche.serverche.htserv.close().listen(myport);
```

## Configure HTTPS server  
- set `https: true` in `stats.json`  
- place `key.pem` and `cert.pem` in your server folder of `index.js`  
- or specify `httpsop` Object in `stats.json` for any additional Node server configuration based on official documentation  
- special __https__ options keys: `keyPath`, `certPath`, `pfxPath`, `caPath`  

## Apache Configuration  

Load or enable in your `httpd` file the __proxy modules__:  

```
LoadModule proxy_module modules/mod_proxy.so  
LoadModule proxy_http_module modules/mod_proxy_http.so  
```

Add to your `vhost` configuration of __ServerName my.nodewebsite.com.localhost__ the proxy line:  

```
ProxyPass /node http://my.nodewebsite.com.localhost:8888/node  
```

__/node__ is your base url, you might omit it in the node url  
__http://my.nodewebsite.com.localhost__ is your node host, use raw __http__ for performance instead of __https__, `ssl` can be enforced from the next server layer of `Apache/NGINX`  
__8888__ is your node.js listen port  

Create folder __node__ in the root of your domain and create __.htaccess__ with the following code:  

```
RewriteEngine On
RewriteBase /

AddOutputFilterByType DEFLATE text/plain
AddOutputFilterByType DEFLATE text/html
AddOutputFilterByType DEFLATE text/xml
AddOutputFilterByType DEFLATE text/css
AddOutputFilterByType DEFLATE application/xml
AddOutputFilterByType DEFLATE application/xhtml+xml
AddOutputFilterByType DEFLATE application/rss+xml
AddOutputFilterByType DEFLATE application/javascript
AddOutputFilterByType DEFLATE application/x-javascript
```

__AddOutputFilterByType DEFLATE__ can exist in several places including root `.htaccess`  
or main `httpd` file, if you have access to it  

```
AddOutputFilterByType DEFLATE text/html text/plain text/xml text/css text/javascript application/javascript
```

Requires `deflate module` enabled.  

```
LoadModule deflate_module modules/mod_deflate.so
```

Sample `vhost` for __localhost__:  
```
<VirtualHost *:80>
	ServerName my.nodewebsite.com.localhost
	ServerAlias my.nodewebsite.com.localhost
	DocumentRoot "Drive:\path\to\website"
	ProxyPass /node http://my.nodewebsite.com.localhost:8888/node
	<Directory "Drive:\path\to\website">
		Options +Indexes +Includes +FollowSymLinks +MultiViews
		AllowOverride All
		Require local
	</Directory>
</VirtualHost>
```

The `Apache` configuration can be modified to work with `NGINX` server.  
`Caching` of assets depends on all the other configurations.  
`Node.js` works with `PHP` simultaneously. Logic is separated by `folder`.  
