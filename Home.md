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
      
      return view('path/sample-page.php', array('pesopay' => $pesopay));
   }
}
```
### sample-page.php
```php
<html>
...

// Render your form opening
// You can customize the attributes of the form
<?php
   $form_attributes = array('name' => 'my-form-name', 'id' => 'my-form-id')
   echo $pp->formOpen($form_attributes);
?>

// Render your form button
// You can also customize the value and attributes of the button
<?php
   $form_attributes = array('value' => 'Button Value', 'class' => 'my-btn-class');
   echo $pp->formButton($button_attributes);
?>

// Close your form
<?php echo $pp->formClose(); ?>
```