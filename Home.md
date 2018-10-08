Welcome to the PesoPay wiki!

## Requirements
- PHP >= 5.6
- PSR-4
- PesoPay merchant id
- Secure hash secret

## Example rendering the form in your page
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
      
      return view('path/sample-page.php', array('pesopay' => $pesopay));
   }
}
```
### sample-page.php
```php
<html>
...

// Open the form.
<?php
   $form_attributes = array('name' => 'my-form-name', 'id' => 'my-form-id');
   echo $pesopay->formOpen($form_attributes);
?>

// Optional.
<?php
   $button_attributes = array('value' => 'Button Value', 'class' => 'my-btn-class');
   echo $pesopay->formButton($button_attributes);
?>

// Close the form.
<?php echo $pesopay->formClose(); ?>
```

### Retrieving the requests using the DataFeed class
This will automatically sanitize the requests that you are trying to retrieve.
```php
<?php
use JeffMabazza\PesoPay\DataFeed;

class MyClass
{
   public function handleDataFeed()
   {
      $datafeed = new DataFeed();
      // To add security, you may choose the request method
      $datafeed = new DataFeed('POST');
      // Or
      $dataFeed->setMethod('POST');

      // Retrieve the request. You may specify the
      // default value on the second parameter.
      // This will return the transactionId or null if not present.
      $transactionId = $dataFeed->get('transactionId');
      // This will return the amount or 0 if not present.
      $amount = $dataFeed->get('amount', 0);
   }
}