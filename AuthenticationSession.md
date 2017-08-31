

## Authentication Service

A service has been created to manage the authentication. The service is create using a factory. This factory is defined in `module.config.php`

```php 
    'service_manager' => [
        'factories' => [
            'AuthService' => 'Warehouse\Factory\AuthServiceFactory',
        ],
    ],
```

The service needs three files:
* `AuthServiceFactory.php` (available in [\module\Warehouse\src\Warehouse\Factory](module/Warehouse/src/Warehouse/Factory/)). It implements `FactoryInterface` and redefine the `createService` function

```php
class AuthServiceFactory implements FactoryInterface
{
    public function createService(ServiceLocatorInterface $serviceLocator)
    {
        return new AuthService($serviceLocator);
    }
}
```

* `AuthServiceInterface.php` (available in [\module\Warehouse\src\Warehouse\Service](module/Warehouse/src/Warehouse/Service/)). It contains two functions:

```php
interface AuthServiceInterface
{
    public function authenticateUser($logon, $password, $rememberMe);

    public function sessionIsValid();
}
```

* `AuthService.php` (available in [\module\Warehouse\src\Warehouse\Service](module/Warehouse/src/Warehouse/Service/)). It extends AuthenticationService:

```php
class AuthService extends AuthenticationService implements AuthServiceInterface
{
    ...
}
```

## Authenticate the user

To authenticate a user, the controller calls the `authenticate()` (inherited from `AuthenticationService`) in the `AuthService` with the logon and password filled by the user. If the `result->isValid()` is `true`, it means that the user is authenticated and can continue on the application. Otherwise, the error message is displayed on the page.

## Session 

The session settings are defined in `session.config.php`:

```php
'session' => [
        'config' => [
            'class' => 'Zend\Session\Config\SessionConfig',
            'options' => [
                'name' => 'warehouse',
                'cookie_httponly' => true,
                'cookie_lifetime' => 3600,
                'gc_maxlifetime' => 3600,
                'remember_me_seconds' => 3600,
            ],
            'authentication_expiration_time' => 1200,
        ],
        'validators' => [
            'Zend\Session\Validator\RemoteAddr',
            'Zend\Session\Validator\HttpUserAgent',
        ],
],
```

## Storage

To store information in the session, I have decided to use the `Zend\Session\Container` linked to the authentication service storage.

A model named `MyAuthStorage` has been defined to specify the content of the storage (available in [\module\Application\src\Application\Model](module/Application/src/Application/Model/)).

A new factory named `Application\Model\MyAuthStorage` is defined in the `module.config.php` file. It initializes the storage model.

```php
        'factories' => [
            'Application\Model\MyAuthStorage' => function($sm){
                $authSessionStorage = new MyAuthStorage('warehouse');
                $config = $sm->get('config');
                $authSessionStorage->setAllowedIdleTimeInSeconds($config['session']['config']['authentication_expiration_time']);
                return $authSessionStorage;
            },
        ],
```

For example to store the logon name in the session, use the following syntax:

```php
$this->getStorage()->setLogonName('johndoe');
$this->getStorage()->setAuthenticationExpirationTime();
$this->setStorage($this->getStorage());
```

### Timeout

Each time the user makes an action on the application, the system controls the session has not be ended (using the `sessionIsValid()` function of the service). If it is the case, the application is automatically redirected to the login page with a "Timeout" message and the session content is clear:

```php
$session = new Container('warehouse');
$session->getManager()->getStorage()->clear('warehouse');
```

Otherwise, the session expiration time is updated:

```php
$this->getStorage()->setAuthenticationExpirationTime();
```

The session timeout (in seconds) is the `authentication_expiration_time` setting in the `session.config.php` file.

