### Injection<br>
First inject ISeznamMapFactory and your service (demo example [here](https://github.com/landrisek/Galileo/blob/master/demo/SeznamService.php)) implementing [\Galileo\ISeznam](https://github.com/landrisek/Galileo/blob/master/interfaces/ISeznam.php).<br>
&nbsp;&nbsp;&nbsp;/** @var \Galileo\ISeznamMapFactory @inject */<br>
&nbsp;&nbsp;&nbsp;&nbsp;public $seznamMapFactory;<br>
&nbsp;&nbsp;&nbsp;/*** @var MyService @inject */<br>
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
You can render onclick handler like this:<br> 
{control seznamMap:show}<br>
or this (for more maps on same pages:<br>
{control seznamMap:show, $myId}<br>
or simply this:<br>
&lt;a class='galileo-seznammap' data-id='seznamMap-0' href='myurl' &gt;Click on me to show map&lt;/a&gt;<br>
or (more maps on same page):<br>
&lt;a class='galileo-seznammap' data-id='seznamMap-{$myId}' href='myurl' &gt;Click on me to show specific map&lt;/a&gt;<br>
Map itself will be rendered as:
{control seznamMap}<br>
or this (for more maps on same pages:<br>
{control seznamMap, $myId}<br>
### [Nette Forms](https://github.com/nette/nette)<br>
After registring in your [configuration file](https://github.com/landrisek/galileo/wiki/Configuration) you use addSeznamMap method in your attached method in same way like [addText](https://api.nette.org/2.4/Nette.Forms.Container.html#_addText) or any other [form method](https://api.nette.org/2.4/Nette.Forms.Container.html):<br>
**onAttached:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;public function attached(Nette\ComponentModel\IComponent $presenter): void {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;parent::attached($presenter);<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if ($presenter instanceof IPresenter) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this->addSeznamMap('myId', 'myLabel');<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
**onSuccess:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;public function success(Form $form): void {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$values = $form->getValues(true);<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$longitude = $values['myId']['latitude'];<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$longitude = $values['myId']['longitude'];<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
In this case it will be used default values and default handler for loading. You can override them by settters:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this->addSeznamMap('myId', 'myLabel');<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->setCenter(["latitude" => 50.43999582410241,<br> 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"longitude" => 13.58970093439586,<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"zoom" => 7,<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"maxLatitude" => 50.795681,<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"minLatitude" => 49.88319,<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"maxLongitude" => 14.21241,<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"minLongitude" => 12.945251])<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->setLink($this->link('myHandler!')<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->setLayer('base');<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->setStyle(['height' => '400px',<br> 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'width' => 'auto;',<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;background: url("/assets/mySpinner.gif") no-repeat center center;']);<br>
For list of layers see [api](https://api.mapy.cz/doc/SMap.html#DEF_BASE) or [source code](https://github.com/landrisek/galileo/blob/master/components/AddMap.php#L35)<br>