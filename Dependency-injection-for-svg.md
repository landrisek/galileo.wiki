### Injection<br>
First inject ISvgmMapFactory and your service (demo example [here](https://github.com/landrisek/Galileo/blob/master/demo/SvgService.php)) implementing [\Galileo\ISvg](https://github.com/landrisek/Galileo/blob/master/interfaces/ISvg.php).<br>
&nbsp;&nbsp;&nbsp;/** @var \Galileo\ISvgMapFactory @inject * /<br>
&nbsp;&nbsp;&nbsp;&nbsp;public $svgMapFactory;<br>
&nbsp;&nbsp;&nbsp;/** @var MyService @inject * /<br>
&nbsp;&nbsp;&nbsp;&nbsp;public $myService;<br>
### Create components
protected function **createComponentSvgMap()** {<br>
&nbsp;&nbsp;&nbsp;&nbsp;return $this->svgMapFactory->create()<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->setSvg($this->myService);<br>
}<br>
### Template<br>
Native template system for Galileo is [latte](https://github.com/nette/latte)<br>
{control svgMap}<br>