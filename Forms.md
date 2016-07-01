# How to use forms

See the directory `theme/forms`.

Then, in your Latte templates, you can access it via global `$Forms` variable by the filename. So the `theme/forms/contact.php` will be in `$Forms['contact']`.

Then in the template, you can output it simply like this: `{$Forms[contact]}`.

Important thing is, to return the form in each definition file.

See the [Nette Forms documentation](https://doc.nette.org/en/2.4/forms).

```php
$form = new Nette\Forms\Form;

// frm container prevents collisions with WordPress namespace.
$c = $form->addContainer('frm');

// then add inputs to the container.
$c->addText('email', 'Your email')
	->addCondition($form::FILLED)
		->addRule($form::EMAIL, 'Please fill in a valid e-mail address.');

$c->addTextarea('message', 'Message')
	->setRequired('Please fill in a message.');

$c->addSubmit('send', 'Send');

// This is MangoPress function to validate a form
if(isFormValid($form, __FILE__)) {
	dump($c->getValues());
}

// Don't forget to return the form in the end!
return $form;
```