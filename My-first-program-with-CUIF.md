I will make things easy.. In a few lines you going to learn how create your first application that opens a Window that tells "Hello word"... In addition with a button to finish the program.

Let me start:

```php
class MyFirstApplication extends cuif\Application {
    public function main() {  // CUIF will call the main();
        $this->openWindow('MyFirstWindow', array('name'=>'Salomon')); // my name, change it for your.
    }
}

class MyFirstWindow extends cuif\Window {
    public function init(array $params = array()) {
		$this->title = 'HELLO!';
		$this->height = 4;
        $this->createLabelBox(1, 0, 'Hello ' . $params['name'] . '!');
		$this->createButton(1, 3, 'Hello CUIF!!')->bind('press', function() {
			$this->_application->end();
		});
    }
}

cuif\CUIF::StartApplication('MyFirstApplication', false);
```
