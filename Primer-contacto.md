# Cargar
Para iniciar la libreria en el proyecto es necesario incluir lo siguiente en nuestro script. Es necesario rellenar los elementos del array con tus datos de amazon MWS

```php
require_once 'vendor/autoload.php';

$client = new MCS\MWSClient([
    'Marketplace_Id' => '',
    'Seller_Id' => '',
    'Access_Key_ID' => '',
    'Secret_Access_Key' => '',
    'MWSAuthToken' => '' // Optional. Only use this key if you are a third party user/developer
]);
```

# Comprobar conexion
Con este fragmento del código comprobamos si podemos acceder a amazon MWS
```php
if ($client->validateCredentials()) {
    // Credentials are valid
} else {
    // Credentials are not valid
}
```

