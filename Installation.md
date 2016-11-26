#prerequisits
* php >=5.5.9
* symfony 3.1.x (see composer.json for details)
* linux based OS
* mysql >=5.5
* apache / nginx 

#installation
### composer:
```composer require mittax/wsse-bundle```

#usage
## Consume a WSSE secured api method.

After installation all defined firewallrules requests are secured with a X-WSSE Header. Generate a X-WSSE Header:

```php 
//your clientobject
$client = $this->container->get('mittax_wsse.client.service.http.request');

//API Url you want to call
$uri = 'http://<yourdomain>/wsse/username';

//the username who wants to access. (Must exists in your user database)
$username = 'yourusername';

//the wsse header to consume secured api
$headerOptions = $client->getWsseHeaderRequestOtionsByUsername($username);

//your serverresponse
$response = $client->request('GET', $uri, $headerOptions);
$response = (string)$response->getBody();

```

##generate a wsse header directly on a commandline
### open a terminal to your projectroot
```php bin/console mittax:wsse:generate-header```

###define firewall rules
