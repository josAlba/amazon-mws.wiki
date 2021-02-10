Para generar etiquetas de envio ( comprar el envio a amazon ), puedes hacerlo directamente si conoces el identificador de la agencia o puedes recuperar un array de agencias disponibles.

## Recuperar agencias
Ver todos los transportistas que ofrece amazon para comparar etiquetas. Hay que pasar un array con los datos de la dirección desde donde se enviaran los pedidos. Esto creara unos **ShippingServiceOfferId** que es un identificador con la propuesta del envio ( precio de la etiqueta con los parametros del bulto a enviar )
```php
$return = $client->GetEligibleShippingServices(
    '{AmazonOrderId}',
    array(
        'name'=>'Nombre de quien lo envia',
        'AddressLine1'=>'Direccion desde donde se envia 1',
        'AddressLine2'=>'Direccion desde donde se envia 2',
        'City'=>'Ciudad',
        'PostalCode'=>'Código postal',
        'CountryCode'=>'Código de pais',
        'BuyerEmail'=>'Email',
        'Phone'=>'Telefono'
    ),
    '{Length}',
    '{Width}',
    '{Height}',
    '{Weight}',
    '{CarrierWillPickUp}', // TRUE o FALSE
);

print_r($return);
```

## Comprar etiqueta
Comprar etiquetas en amazon.
```php
$return = $client->CreateShipment(
    '{AmazonOrderId}',
    array(
        'name'=>'Nombre de quien lo envia',
        'AddressLine1'=>'Direccion desde donde se envia 1',
        'AddressLine2'=>'Direccion desde donde se envia 2',
        'City'=>'Ciudad',
        'PostalCode'=>'Código postal',
        'CountryCode'=>'Código de pais',
        'BuyerEmail'=>'Email',
        'Phone'=>'Telefono'
    ),
    '{ShippingServiceId}',
    '{Length}',
    '{Width}',
    '{Height}',
    '{Weight}',
    '{CarrierWillPickUp}',      // No obligatoria, TRUE o FALSE
    '{ShippingServiceOfferId}', // No obligatoria, 
    '{CustomTextForLabel}',     // No obligatoria, 
    '{StandardIdForLabel}',     // No obligatoria, 
    '{LabelFormat}',            // No obligatoria, PNG, ZPL203
    '{bulto_type_unit_dimensions}', // No obligatoria, 
    '{bulto_type_unit_weight}' // No obligatoria, 

);

print_r($return);
```

## Almacenar la etiqueta
Guarda la etiqueta recuperada por la compra, en un fichero. En este fragmento lo que se consigue es almacenar la etiqueta creada en un fichero ya sea .zpl o .png .
```php
$return = $client->LabelShipmentToFile(
    '{ReturnCreateShipment}',
    '{file}'
);

```
