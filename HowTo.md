## Localhost development  
Configure __hosts__ file if you have to __/etc/hosts__ and add your subdomain:  
```
127.0.0.1 localhost
127.0.0.1 my.nodewebsite.com.localhost
```

## Open terminal in the node.js server folder  
Execute __node index.js__ and start the server.  

## Apache Configuration  

Load or enable in your httpd file the proxy modules:  

```
LoadModule proxy_module modules/mod_proxy.so  
LoadModule proxy_http_module modules/mod_proxy_http.so  
```

Add to your vhost configuration of __ServerName my.nodewebsite.com.localhost__ the proxy line:  

```
ProxyPass /node http://my.nodewebsite.com.localhost:8888/node  
```

__/node__ is your base url, you might omit it in the node.js url  
__http://my.nodewebsite.com.localhost__ is your node.js host  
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

__AddOutputFilterByType DEFLATE__ can be placed in several places including root .htaccess  
including your main httpd file, if you have access to it

```
AddOutputFilterByType DEFLATE text/html text/plain text/xml text/css text/javascript application/javascript
```

Requires deflate module enabled.

```
LoadModule deflate_module modules/mod_deflate.so
```

Sample vhost for localhost:  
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

The Apache configuration can be modified to work with NGINX server.  
Caching of assets depends on all the other configurations.  
Node.js works with PHP simultaneously. Logic is separated by folder.  
