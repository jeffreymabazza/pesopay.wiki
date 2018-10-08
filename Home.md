Welcome to the PesoPay wiki!

## Requirements
- PesoPay merchant id
- PSR-4
- Secure hash secret

## Example
```php
<?php
use JeffMabazza\PesoPay\PesoPay;

class MyClass
{
   public function renderPage()
   {
      $pesopay = new PesoPay();
      // Set the parameters...
      $pesopay->setFormParameters(array(...))
      // Or set individually...
      $pesopay->setFormParameter('merchantId', '123456');
      $pesopay->setFormParameter('amount', '100.00');
      
      return view('my-path-to-resources', array('pesopay' => $pesopay));
   }
}
```php

Test