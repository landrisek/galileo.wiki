1) Install [composer](https://getcomposer.org/download/) if you don't have it yet<br>
2) **Add to your composer.json repositories section**<br>
"repositories": {<br>
&nbsp;&nbsp;&nbsp;&nbsp;"landrisek/Galileo": {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"type": "package",<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"package": {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"name": "landrisek/Galileo",<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"version": "0.9",<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"source": {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"url": "https://github.com/landrisek/Galileo/",<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"type": "git",<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"reference": "master"<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
}<br>
**And to require section:**<br>
"require": {<br>
&nbsp;&nbsp;&nbsp;&nbsp;"landrisek/Galileo": "0.9",<br>
}<br>

Creating repositories section can be little annoying but it is neccessary to make clear that Galileo is still evolving. In future it will be replaced by simple "landrisek/Galileo" require statement. <br>

3) Run composer require landrisek/Galileo:0.9<br>
4) Copy files from Galileo/assets to your assets folder and add to galileo configuration section name of folder under key **assets** (see [wiki configuration page](https://github.com/landrisek/Galileo/wiki/Configuration))<br>
5) Register extension in configuration file (see [wiki configuration page](https://github.com/landrisek/Galileo/wiki/Configuration))<br>
You can find more in [config folder](https://github.com/landrisek/Galileo/tree/master/config)
### PHP Vendor dependencies: 
[Nette framework](https://nette.org/)<br>
### JS Node dependencies: 
[jquery](https://jquery.com/)<br>
You can find more in [config folder](https://github.com/landrisek/Masala/tree/master/config)
