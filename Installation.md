#prerequisits
* php >=5.5.9
* symfony 3.1.x (see composer.json for details)
* linux based OS
* mysql >=5.5
* apache / nginx 

#installation
### composer:
```composer require mittax/wsse-bundle```

###usage



All Requests are secured with a X-WSSE Header. Generate a X-WSSE Header:

```php 
$path = http://<yourdomain>'/wsse/adminusername';
$response = $this->_requestClient->request('GET', $path, $this->_wsseHeaderOptions);
$response = (string)$response->getBody();

```
