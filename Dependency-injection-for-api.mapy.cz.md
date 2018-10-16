### Injection<br>
First inject ISeznamMapFactory and your service (demo example [here](https://github.com/landrisek/Galileo/blob/master/demo/SeznamService.php)) implementing [\Galileo\ISeznam](https://github.com/landrisek/Galileo/blob/master/interfaces/ISeznam.php).<br>
&nbsp;&nbsp;&nbsp;/** @var \Galileo\ISeznamMapFactory @inject */<br>
&nbsp;&nbsp;&nbsp;&nbsp;public $seznamMapFactory;<br>
&nbsp;&nbsp;&nbsp;/** @var MyService @inject */<br>
&nbsp;&nbsp;&nbsp;&nbsp;public $myService;<br>
### Create components
protected function **createComponentSeznamMap()** {<br>
&nbsp;&nbsp;&nbsp;&nbsp;return $this->seznamMapFactory->create()<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->setSeznam($this->myService);<br>
}<br>
If you want to hide map and display it on click you have to call hide method on injected factory<br>
&nbsp;&nbsp;&nbsp;&nbsp;->hide(true)<br>
&nbsp;&nbsp;&nbsp;&nbsp;or:<br>
&nbsp;&nbsp;&nbsp;&nbsp;->hide($myClause)<br>
and [call render method in template](https://github.com/landrisek/Galileo/blob/master/components/SeznamMap.php#L68):<br>
{control seznamMap:show}<br>
### Multiple injection in more [nette components](https://github.com/nette/nette)<br>
Use internal method [clone()](https://github.com/landrisek/Galileo/blob/master/components/SeznamMap.php#L40)
protected function **createComponentSeznamMap()** {<br>
&nbsp;&nbsp;&nbsp;&nbsp;return $this->seznamMapFactory->clone()<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->setSeznam($this->myService);<br>
}<br>
### Template<br>
Native template system for Galileo is [latte](https://github.com/nette/latte)<br>
{control seznamMap}<br>