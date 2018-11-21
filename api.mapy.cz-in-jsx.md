## Header in template
According to [official documentation](https://api.mapy.cz/view?page=instruction):<br>
<script src="https://api.mapy.cz/loader.js"></script><br>
<script>Loader.load()</script><br>
## React Component
import SeznamMap from './SeznamMap.jsx'<br>
<SeznamMap center={this.state.myCenter}<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;style={this.state.myStyle]}<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;markers={this.state.myInitializationMarkers} /><br>
after calling render() of your parent component you have to add:<br>
require('./SeznamMap.js')<br>
Reason is that seznam map api does not work well inside child component in React.<br>