Para recuperar los pedidos es necesario introducir la fecha desde la que se quiere recuperar.

## Recuperar pedidos
```php
$fromDate = new DateTime('2016-01-01');
$orders = $client->ListOrders($fromDate);
foreach ($orders as $order) { 
    print_r($order);
}
```

## Recuperar lineas del pedido
Podemos recuperar las lineas de un pedido pasando como parametro el identificador del pedido.
```php
$items = $client->ListOrderItems("AmazonOrderId");
print_r($items);
```

## Ejemplo
En este ejemplo recupera el pedido y las lineas del mismo.
```php
$fromDate = new DateTime('2016-01-01');
$orders = $client->ListOrders($fromDate);
foreach ($orders as $order) {
    $items = $client->ListOrderItems($order['AmazonOrderId']);
    print_r($order);
    print_r($items);
}
```