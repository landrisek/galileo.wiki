### Injection<br>
First inject ISeznamMapFactory and your service implementing \Galileo\ISeznam.<br>
/** @var \Galileo\ISeznamMapFactory @inject */<br>
&nbsp;&nbsp;&nbsp;&nbsp;public $seznamMapFactory;<br>
/** @var MyService @inject * /<br>
&nbsp;&nbsp;&nbsp;&nbsp;public $myService;<br>
### Presenter action method<br>
Define your **builder** (value objects) source tables, selection of columns and where clauses in presenter action method by similar way as in Nette Database:<br>
public **actionDefault**($value) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;$this->grid->table('table')<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->where('column', $value);<br>
}<br>
As third parameter you can include **callback which if return false, then given where clause will be omited**.<br>
&nbsp;&nbsp;&nbsp;&nbsp;->where('column', $value, function($value) { return !empty($value); })<br>
**Native queries** are supported by method leftJoin / innerJoin / join which when used, it is obvious **NetteDatabase** with foreign key cannot be used:<br>
&nbsp;&nbsp;&nbsp;&nbsp;->leftJoin('table ON table.column = table2.column2')<br>
### Create components
protected function **createComponentMasala()** {<br>
&nbsp;&nbsp;&nbsp;&nbsp;return $this->MasalaFactory->create()<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->setGrid($this->grid);<br>
}<br>
protected function **createComponentMasalaForm**() {<br>
&nbsp;&nbsp;&nbsp;&nbsp;return $this->masalaFormFactory->create()<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->setRow($this->row);<br>
}<br>
### IBuilder in repository class<br>
You can add grid dependency in model and define all necessary sources and clauses directly in your repository<br>
public function __construct(\Masala\IBuilder $grid) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;$this->grid = $grid<br>
}<br>
/** @return \Masala\IBuilder */<br>
public function getGrid($value) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;return $this->grid->table($this->getSource())<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->where('column', $value);<br>
}<br>
In this way you can have queries outside of presenters and keep your code clean.<br>
### Template<br>
Native template system for Masala is [latte](https://github.com/nette/latte)<br>
{control masala}<br>
{control masalaForm}<br>
### Using more grids on same page<br>
**Action method in presenter:**<br>
public **actionDefault()** {<br>
&nbsp;&nbsp;&nbsp;&nbsp;$this->grid->table($table)<br>
&nbsp;&nbsp;&nbsp;&nbsp;$this->anotherGrid->cloned()->table($table)<br>
}<br>
**Create component method:**<br>
protected function createComponentAnotherMasala() {<br>
&nbsp;&nbsp;&nbsp;&nbsp;return $this->MasalaFactory->cloned()->create()<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->setGrid($this->anotherGrid);<br>
}<br>