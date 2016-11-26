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

This will output your headerstring like that.

```UsernameToken Username="mittax", PasswordDigest="ZWQ0MWRiMGFhODhlYTI0M2FlMGZiNDk4NzY5MWNjMmJhMDcyN2ZmZmQ4YTE1YTVhYTAxMTkzMjkxNTYxYWYwM2Y3YjMyZmVhYjJmMjBjNWM4ODFiYjliYzBiZDgxMjE0ZWUyYmUzYjFiODg5MmJmN2I2NTI2ZTk0NDZmNDM3ZDI=", Nonce="MTMyNTgzYTFjNDMxOWJlOA==", Created="2016-11-26T23:35:31+0000"```

Put that Headerstring with a Headervariable X-WSSE on your request (Postman for instance) 

###define firewall rules
app/config/comfig.yml

By Default FOS_Userbundle is used with following configuration:
```yaml 
fos_user:
    db_driver: orm # other valid values are 'mongodb', 'couchdb' and 'propel'
    firewall_name: wsse_secured
    user_class: Mittax\WsseBundle\Entity\User #you can use the default fos_user implementation, the mittax entity or your own entityclass
```