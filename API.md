<p>The Doodle3D WiFi-Box makes <a href="http://doodle3d.com/wifi-box/#compatibility">almost all 3D printers</a> wirelessly controllable through a simple <a href="http://www.restapitutorial.com/lessons/whatisrest.html">REST API</a>. This means you can control them using <a href="http://processing.org/">Processing</a>, <a href="http://openframeworks.cc/">openFrameworks</a>, <a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript">JavaScript</a>, <a href="http://www.arduino.cc/">Arduino</a>, <a href="http://libcinder.org/">Cinder</a> etc. Basically any language that can send and receive HTTP requests (AJAX).</p>
<div id="magicdomid62">
	So what could you make? You can think of <a href="http://www.doodle3d.com">Doodle3D</a> as the first application written on top of the API, it makes 3D printing a simple sketch child's play. Another example is <a href="http://wiki.ultimaker.com/Cura">Cura</a>, which uses the API to enable wirelessly sending a print to your printer. Using the WiFi-Box you could control a printer using a Kinect, influence a print with sound input, maybe create a cup designer or adding an embeddable print button to an existing design application.</div>
<h3>
	Doodle3D API</h3>
<p>Our API enables you to go to a url, and retrieve a <a href="http://json.org/">json</a> object with information. Like retrieving status info using the following url:<br />
	<em>{ip address of WiFi-Box}/d3dapi/info/status</em>&nbsp;<br />
	This will give you among other things the status of your printer:</p>

```
{
    data:
    {
        state: "printing",
        hotend: 27,
        hotend_target: 220,
        bed: 30,
        bed_target: 70,
        current_line: 5,
        buffered_lines: 200,
        total_lines: 2000,
        has_control: true,
    },
    status: "success"
}
```

<div>
	But you can also set things in motion, you could for example print something by sending <a href="http://www.doodle3d.com/help/g-code">G-code</a> in a POST request to the following url:<br />
	<em>{ip address of WiFi-Box}/d3dapi/printer/print</em></div>
<div>
	A basic example in html:</div>

```html
<html>
<body>
    <form action="http://192.168.5.1/d3dapi/printer/print" 
        enctype="x-www-form-urlencoded" method="POST">
        <textarea name="gcode">G1 X100 Y100</textarea>
        <input type="hidden" name="start" value="true">
        <input type="hidden" name="first" value="true">
        <input type="submit" value="Print" />
    </form>
</body>
</html>
```
<div id="magicdomid4">
	The basic guidelines are:</div>
<ul>
	<li>
		Read-only requests are send as GET, with arguments encoded in the url.</li>
	<li>
		State-changing requests are send as POST, with arguments encoded like forms do (similar to GET but transmitted as post data instead).</li>
	<li id="magicdomid5">
		Responses always contain <a href="http://json.org/">json</a> data as detailed below and always share some basic uniformity (see <a href="http://labs.omniti.com/labs/jsend">http://labs.omniti.com/labs/jsend</a>&nbsp;).</li>
</ul>
<p>Tip: you can always use the IP address <em>http://192.168.5.1/</em> when the WiFi-Box is connected to your computer by an ethernet cable.</p>
<p>More technical info can be found at our&nbsp;<a href="/help/wiki">wiki</a>. You can also browse through our source code for more (up to date) undocumented features:</p>
<ul>
	<li>
		<a href="https://github.com/Doodle3D/doodle3d-firmware/tree/master/src/rest/api">API sourcecode in Lua</a></li>
	<li>
		<a href="github.com/Doodle3D/doodle3d-client/blob/master/js_src/Printer.js">usage in Javascript in our code</a></li>
	<li>
		<a href="https://github.com/Doodle3D/doodle3d-server/blob/master/js/main.js">pairing using connect.doodle3d</a> and&nbsp;<a href="http://connect.doodle3d.com/api/list.php">listing WiFiBoxes connected to your network</a></li>
</ul>
<h3>
	REST API's</h3>
<div>
	More background on REST API's:</div>
<ul>
	<li>
		<a href="http://www.restapitutorial.com/">REST API Tutorial </a></li>
	<li>
		<a href="https://www.youtube.com/watch?v=mj8_w11MvH8">P5.js Giphy API tutorial</a></li>
	<li>
		<a href="http://stackoverflow.com/a/671132">What exactly is RESTful programming?</a></li>
	<li>
		<a href="https://en.wikipedia.org/wiki/Representational_State_Transfer">Representational state transfer</a></li>
	<li>
		<a href="https://www.youtube.com/watch?v=YCcAE2SCQ6k">Intro to REST</a></li>
	<li>
		<a href="http://youtu.be/QSUnBPv4iQ0">What is an api?</a></li>
	<li>
		<a href="http://blog.blprnt.com/blog/blprnt/processing-json-the-new-york-times">Processing, JSON &amp; The New York Times</a></li>
</ul>
<p>We are not the first to open up a REST API, other examples:</p>
<ul>
	<li>
		<a href="https://dev.twitter.com/docs/api/1.1">Twitter </a></li>
	<li>
		<a href="https://developers.facebook.com/docs/graph-api/">Facebook</a></li>
	<li>
		<a href="http://developer.github.com/v3/">Github</a></li>
	<li>
		<a href="https://secure.flickr.com/services/api/">Flickr</a></li>
	<li>
		<a href="https://api.stackexchange.com/">Stack overflow</a></li>
	<li>
		<a href="http://developer.wordpress.com/docs/api/">Wordpress</a></li>
	<li>
		<a href="http://www.tumblr.com/docs/en/api/v2">Thumblr</a></li>
	<li>
		<a href="http://instagram.com/developer/">Instagram</a></li>
	<li>
		<a href="https://developers.google.com/maps/documentation/webservices/">Google Maps</a></li>
	<li>
		<a href="http://developer.nytimes.com/">New York Times</a></li>
</ul>
<p>Tools:</p>
<ul>
	<li>
		Use <a href="http://jsonview.com/">JSONView</a> to make json more readable in your browser.</li>
	<li>
		Use a REST client to test sending post requests from your browser.
		<ul>
			<li>
				<a href="http://restclient.net/">RESTClient</a> for Firefox</li>
			<li>
				<a href="http://getpostman.com/">Postman</a> for Chrome</li>
		</ul>
	</li>
	<li>
		<a href="https://github.com/Doodle3D/HTTProcessing">A Processing library for simple HTTP communication</a></li>
	<li>
		<a href="https://github.com/francisli/processing-http">An alternative Processing library for simple HTTP communication</a></li>
	<li>
		<a href="https://github.com/Doodle3D/Doodle3D-processing">Download our own Processing library</a></li>
	<li>
		<a href="https://github.com/Doodle3D/Doodle3D-processing-examples">Downloadable Processing examples for the Doodle3D API</a></li>
</ul>
<h3>
	Examples</h3>
<h4>
	jQuery: request printer status</h4>

```html
<html>
<head>
    <script src="http://code.jquery.com/jquery-1.11.0.min.js"></script>
    <script>
    var api = "http://192.168.5.1/d3dapi/"; //you can use this address when using the UTP cable
    $(function() {
        
        //get current status from Doodle3D WiFiBox
        $.ajax({
          url: api+"info/status",
          dataType: 'json',
          success: function(response) {
            $("#divStatus").html("status: " + response.data.state);
          }
        });
    
    });
    </script>
</head>
<body>

    <div id="divStatus"></div>

</body>
</html>
```
<h4>
	jQuery: generate a list of boxes on your network:</h4>

```html
<html>
<head>
    <script src="http://code.jquery.com/jquery-1.11.0.min.js"></script>
    <script>

    var api = "http://connect.doodle3d.com/api/";
    $(function() {
        
        var list = $("#boxes");
        $.ajax({
          url: api+"list.php",
          dataType: 'json',
          success: function(response) {
            var boxes = response.data;
            jQuery.each(boxes, function (index,box) {
                list.append("<li><a href='http://"+box.localip+"'>"+box.wifiboxid+"</a></li>");
            });
          }
        });
    });

    </script>
</head>
<body>

    <ul id="boxes"></ul>

</body>
</html>
```
<h4>
	Processing: request boxes on your network:</h4>
<p>Using the <a href="https://github.com/runemadsen/HTTProcessing">HTTProcessing library</a> (you can import it through the Library manager)</p>

```java
import httprocessing.*;

GetRequest get = new GetRequest("http://connect.doodle3d.com/api/list.example");
get.send(); // program will wait untill the request is completed
println("response: " + get.getContent());

JSONObject response = JSONObject.parse(get.getContent());
println("status: " + response.getString("status"));
JSONArray boxes = response.getJSONArray("data");
println("boxes: ");
for(int i=0;i<boxes.size();i++) {
  JSONObject box = boxes.getJSONObject(i);
  println("  wifiboxid: " + box.getString("wifiboxid"));
}
```
<p>There are <a href="https://github.com/BartZuidervaart/Doodle3D">downloadable examples</a>&nbsp;to help you get started with the API through processing or you can download our own library <a href="https://github.com/Doodle3D/Doodle3D-processing">here</a>. Unfortunately we haven't got a importable library yet.</p>
<h3>
	API Reference</h3>
<h4>
	Categories</h4>
<ul>
	<li>
		<a href="#config">config</a></li>
	<li>
		<a href="#info">info</a></li>
	<li>
		<a href="#network">network</a></li>
	<li>
		<a href="#printer">printer</a></li>
	<li>
		<a href="#sketch">sketch</a></li>
	<li>
		<a href="#system">system</a></li>
	<li>
		<a href="#test">test</a></li>
	<li>
		<a href="#update">update</a></li>
</ul>
<p>&nbsp;</p>
<h4>
	<a id="config" name="config"></a>Config</h4>
<p>The&nbsp;<em>config API</em> allows you to change the settings stored on the Doodle3D WiFi-Box, like the default bed temperature.</p>
<h5 style="font-family: 'Helvetica Neue',Helvetica,Arial,sans-serif; color: rgb(51, 51, 51);">
	Retrieve the list of setting keys and their values</h5>
<p>GET:&nbsp;<a href="http://192.168.5.1/d3dapi/config/all">/config/all</a></p>
<p>response: returns all keys and their values.</p>

```
{
  data: {
    doodle3d.simplify.minDistance: 3,
    printer.baudrate: "115200",
    printer.bed.height: 220,
    printer.bed.temperature: 70,
    printer.bed.width: 220,
    ....etc.....
    },
    "status": "success"
}
```
<h5 style="font-family: 'Helvetica Neue',Helvetica,Arial,sans-serif; color: rgb(51, 51, 51);">
	Retrieve the value of a key</h5>
<p>GET:&nbsp;<a href="http://192.168.5.1/d3dapi/config/?printer.type=">/config/?printer.type=</a></p>
<p>This call&nbsp;returns the value of a certain&nbsp;key&nbsp;(in this case printer.type) from the settings panel.</p>
<p>response:&nbsp;</p>

```
{
    data:
    {
        printer.type: "ultimaker"
    },
    status: "success"
}
```
<h5 style="font-family: 'Helvetica Neue',Helvetica,Arial,sans-serif; color: rgb(51, 51, 51);">
	Change the value of a key</h5>
<p>POST:&nbsp;<a href="http://192.168.5.1/d3dapi/config">/config</a><br />
	requires: key=value<br />
	enctype:&nbsp;x-www-form-urlencoded</p>
<p>Example:</p>

```html
<form action="http://192.168.5.1/d3dapi/config" enctype="x-www-form-urlencoded" method="POST">
<label>Printer temperature:</label>
<input type="text" name="printer.temperature" value="230"/>
<input type="submit"/>
</form>
```
<p>response:</p>

```
{
    data:
    {
        more_info: "http://doodle3d.com/api",
        substituted_ssid: "Doodle3D-87354A",
        validation:
        {
            printer.temperature: "ok"
        }
    },
    status: "success"
}
```
<p>&nbsp;</p>
<h4>
	<a id="info" name="info"></a>Info</h4>
<h5>
	Basic info</h5>
<p>GET:&nbsp;<a href="http://192.168.5.1/d3dapi/info/">/info</a></p>
<p>Implemented since version 0.10.2</p>
<p>response:</p>

```
{
    data:
    {
        wifibox: Doodle3D-4CC2FE
    },
    status: "success"
}
```
<h5>
	Get status info</h5>
<p>GET:&nbsp;<a href="http://192.168.5.1/d3dapi/info/status">/info/status</a></p>
<p>Combination of:</p>
<ul>
	<li>
		printer/state</li>
	<li>
		printer/temperature</li>
	<li>
		printer/progress</li>
	<li>
		info/access</li>
</ul>
<p>response:</p>

```
{
    data:
    {
        bed: 0,
        bed_target: 0,
        buffered_lines: 0,
        current_line: 0,
        has_control: true,
        hotend: 20,
        hotend_target: 0,
        state: "idle",
        total_lines: 0,
    },
    status: "success"
}
```
<p>or when there's no printer connected:</p>

```
{
    data:
    {
        more_info: "http://doodle3d.com/api",
        state: "disconnected",
    },
    status: "success"
}
```
<h5>
	Download logfiles</h5>
<p>GET:&nbsp;<a href="http://192.168.5.1/d3dapi/info/logfiles">/info/logfiles</a></p>
<p>response:</p>
<p><em>wifibox-logs.tgz</em> will be returned as a download.</p>
<h5>
	Check whether you are in control of the printing process</h5>
<p>GET: <a href="http://192.168.5.1/d3dapi/info/access">/info/access</a></p>
<p>&nbsp;</p>
<h4>
	<a id="network" name="network"></a>Network</h4>
<h5>
	Scan for available wireless networks</h5>
<p>GET:&nbsp;<a href="http://192.168.5.1/d3dapi/network/scan">/network/scan</a></p>
<h5>
	List known networks</h5>
<p>GET: <a href="http://192.168.5.1/d3dapi/network/known">/network/known</a></p>
<h5>
	Info about the current network</h5>
<p>GET: <a href="http://192.168.5.1/d3dapi/network/status">/network/status</a></p>
<h5>
	Connect to an existing WiFi network</h5>
<p>POST: <a href="http://192.168.5.1/d3dapi/network/associate">/network/associate</a></p>
<p><strong>ssid:</strong> (string) (required) name of WiFi network<br />
	<strong>phrase:</strong> (string) (optional) password of WiFi network<br />
	<strong>recreate:</strong> (bool) (optional) should the configuration be recreated or just updated?</p>
<h5>
	Disconnects from the current WiFi network</h5>
<div>
	POST: <a href="http://192.168.5.1/d3dapi/network/disassociate">/network/disassociate</a></div>
<h5>
	Activate a Wireless AccessPoint</h5>
<p>POST: <a href="http://192.168.5.1/d3dapi/network/openap">/network/openap</a></p>
<div>
	Activate an accesspoint using the ssid and&nbsp;key stored in <a href="http://192.168.5.1/d3dapi/config/?network.ap.ssid=">/config/?network.ap.ssid=</a>&nbsp;and <a href="http://192.168.5.1/d3dapi/config/?network.ap.key=">/config/?network.ap.key=</a></div>
<h5>
	Remove a network from known networks</h5>
<p>POST: <a href="http://wifibox/network/remove">/network/remove</a></p>
<p><strong>ssid:</strong> (string) (required)</p>
<h5>
	Signin at connect.doodle3d.com</h5>
<p>GET: <a href="http://192.168.5.1/d3dapi/network/signin">/network/signin</a></p>
<p>When connected to the internet through an existing WiFi network you can use this method to signin at <a href="http://connect.doodle3d.com">connect.doodle3d.com</a>.</p>
<h5>
	Check if WiFi-Box is alive</h5>
<p>GET: <a href="http://wifibox/d3dap/network/alive">/network/alive</a></p>
<p>This method will always return 'alive' when it is called. It's meant to be a light-weight way of checking if the browser can still reach the WiFiBox.</p>
<p>&nbsp;</p>
<h4>
	<a id="printer" name="printer"></a>Printer</h4>
<p>Control the 3D printer.</p>
<h5>
	Request the printer temperatures</h5>
<p>GET: <a href="http://192.168.5.1/d3dapi/printer/temperature">/printer/temperature</a></p>
<h5>
	Request the progress of a print</h5>
<p>GET: <a href="http://192.168.5.1/d3dapi/printer/progress">/printer/progress</a></p>
<h6>
	Response fields</h6>
<ul>
	<li>
		<em>current_line</em>: the line currently being printed, reset to 0 when the G-Code buffer is cleared</li>
	<li>
		<em>buffered_lines</em>: the amount of lines currently buffered (lines that have been printed are removed from the buffer)</li>
	<li>
		<em>total_lines</em>: the total amount of lines that have been added since the last buffer clear or, if set, the total number of lines to be sent as specified in a printer/print call (introduced in v0.10.10-a)</li>
	<li>
		<em>buffer_size</em>: the current amount of bytes in the buffer (introduced in v0.10.10-a)</li>
	<li>
		<em>max_buffer_size</em>: the maximum size (in bytes) of the buffer, note that this might be a dynamic value (introduced in v0.10.10-a)</li>
	<li>
		<em>seq_number</em>: the last sequence number accepted by the print server, -1 if not set; reset to -1 when the G-Code buffer is cleared (introduced in v0.10.10-d)</li>
	<li>
		<em>seq_total</em>: the total number of chunks the print server is expecting to be receiving, -1 if not set; reset to -1 when the G-Code buffer is cleared (introduced in v0.10.10-d)</li>
</ul>
<p>GET: <a href="http://192.168.5.1/d3dapi/printer/state">/printer/state</a></p>
<p>Possible printer states:</p>
<ul>
	<li>
		<em>unknown</em>: not sure what's going on</li>
	<li>
		<em>disconnected</em>: printer disconnected</li>
	<li>
		<em>connecting</em>: printer connecting (printer found, but driver has not yet finished setting up the connection)</li>
	<li>
		<em>idle</em>: printer found and ready to use, but idle</li>
	<li>
		<em>buffering</em>: printer is buffering (recieving) data, but not yet printing</li>
	<li>
		<em>printing</em>: the printer is printing</li>
	<li>
		<em>stopping</em>: when you stop (abort) a print it prints the endcode</li>
</ul>
<h5>
	Request all supported printer types</h5>
<p>GET:&nbsp;<a href="http://192.168.5.1/d3dapi/printer/listall">/printer/listall</a></p>
<h5>
	Make the printer heatup to the heatup temperature</h5>
<p>POST: <a href="http://192.168.5.1/d3dapi/printer/heatup">/printer/heatup</a></p>
<p>This heatup temperature is stored in config</p>
<h5>
	Make the printer print something</h5>
<p>POST: <a href="http://192.168.5.1/d3dapi/printer/print">/printer/print</a></p>
<div>
	<strong>gcode:</strong> (string) (required) See: <a href="http://www.doodle3d.com/help/g-code">G-Code</a> (please limit the amount of GCODE to 500 lines).<br />
	<strong>clear:</strong> (bool) (optional) (default: false) Normally gcode chunks will be concatenated, but if you set this to true the buffer is cleared first.</div>
<div>
	<strong>first:</strong> (deprecated since v0.10.10-a) An alias for the 'clear' parameter.</div>
<div>
	<strong>start:</strong> (bool) (optional) (default: false) Only when this argument is true will printing be started.</div>
<div>
	<strong>total_lines</strong>: (int) (optional) The total number of lines that is going to be sent; if sent, this will be used as the total when reporting progress, otherwise the amount of lines sent so far is reported. (introduced in v0.10.10-a)</div>
<div>
	<strong>seq_number:</strong> (int) (optional) See <a href="#printer-sequence-numbering">sequence numbering</a> below.</div>
<div>
	<strong>seq_total:</strong> (int) (optional) See <a href="#printer-sequence-numbering">sequence numbering</a> below.</div>
<div>
	&nbsp;</div>
<div>
	By sending <a href="http://www.doodle3d.com/help/g-code">G-Code</a> you can instruct the printer to do something.</div>
<div>
	Note that sequence numbering and the fail message which notifies the G-Code buffer is full have been introduced in v0.10.10-a.</div>
<div>
	&nbsp;</div>
<div>
	Example:</div>

```html
<html>
<body>

    <form action="http://192.168.5.1/d3dapi/printer/print"
        enctype="x-www-form-urlencoded" method="POST">
        <textarea name="gcode">G1 X100 Y100</textarea>
        <input type="hidden" name="start" value="true">
        <input type="hidden" name="first" value="true">
        <input type="submit" value="Print" />
    </form>

</body>
</html>
```
<h6>
	<a id="printer-sequence-numbering" name="printer-sequence-numbering"></a>Sequence numbering</h6>
<p>The WiFi-Box supports doing basic consistency checks on chunks of G-Code sent to it, which can in some cases be useful to detect problems for example with a busy or unstable network. In practice however, this is not needed. To use the mechanism, supply the total number of chunks to be sent as <em>seq_total</em> and number each consecutive chunk in <em>seq_number</em>, starting at 0 (so the highest chunk number is the total - 1).</p>
<p>Associated failure codes are: <em>seq_num_missing</em> (number was sent before but not this time), <em>seq_num_mismatch</em> (number did not increment by 1, or is &gt;= the total), <em>seq_ttl_missing</em> (...), <em>seq_ttl_mismatch</em> (not last one), <em>seq_src_missing</em> and <em>seq_src_mismatch</em> (the box expected to receive data from another IP address which was already sending its G-Code).</p>
<h6>
	G-Code buffer full</h6>
<p>Apart from a regular OK response, or the failures associated with sequence numbering, the box can also respond with <em>buffer_full</em>. This means that it first needs to print G-Code that has already been sent, to make room for new code. It is advisable to wait a few minutes before retrying to send data; in the future, the maximum buffer size will be reported in the status endpoint (under <a href="#info">info</a>), so it becomes possible to wait 'more intelligently'.</p>
<h6>
	Response fields</h6>
<ul>
	<li>
		<em>gcode_clear</em>: true if 'clear' was set in the request and if the buffer has been cleared successfully</li>
	<li>
		<em>gcode_print</em>: true if 'start' was set in the request and if the print has been started successfully</li>
	<li>
		<em>gcode_append</em>: the number of G-Code lines that have been added in this request</li>
	<li>
		<em>seq_number</em>: the last sequence number accepted by the print server, -1 if not set; reset to -1 when the G-Code buffer is cleared (introduced in v0.10.10-d)</li>
	<li>
		<em>seq_total</em>: the total number of chunks the print server is expecting to be receiving, -1 if not set; reset to -1 when the G-Code buffer is cleared (introduced in v0.10.10-d)</li>
</ul>
<h6>
	Example responses</h6>
<pre>
/* Example response when both the 'clear' and 'start' fields were set to true in the request. */
{
    data:
    {
        gcode_append: 21485,
        gcode_clear: true,
        gcode_print: true,
        seq_number: 0,
        seq_total: 352
    },
    status: "success"
}

/* Example response when the G-Code buffer is full */
{
    data:
    {
        seq_number: 137,
        seq_total: 352,
        status: "buffer_full"
    },
    msg: "could not add gcode (buffer_full)",
    status: "fail"
}</pre>
<h5>
	Make the printer stop the running print</h5>
<p>POST: <a href="http://192.168.5.1/d3dapi/printer/stop">/printer/stop</a></p>
<p><strong>gcode:</strong> (string) (optional) See: <a href="/help/node/121">G-Code</a> (please limit the amount of GCODE to 500 lines)</p>
<p>Stops the current print as soon as possible and clears the G-Code buffer. You can also add some <a href="/help/node/121">G-Code</a> for a finishing move.</p>
<p>&nbsp;</p>
<h4>
	<a id="sketch" name="sketch"></a>Sketch</h4>
<p>Manage the sketches saved on the WiFi-Box.</p>
<p>GET: <a href="http://192.168.5.1/d3dapi/sketch/?id=1">/sketch/?id=1</a></p>
<p>POST: <a href="http://192.168.5.1/d3dapi/sketch">/sketch</a></p>
<p><strong>data:</strong> (string) (required)</p>
<p>GET: <a href="http://192.168.5.1/d3dapi/sketch/status">/sketch/status</a></p>
<p>POST: <a href="http://192.168.5.1/d3dapi/sketch/clear">/sketch/clear</a></p>
<p>&nbsp;</p>
<h4>
	<a id="system" name="system"></a>System</h4>
<p>GET:&nbsp;<a href="http://192.168.5.1/d3dapi/system/fwversions">/system/fwversions</a></p>
<p>&nbsp;</p>
<h4>
	<a id="update" name="update"></a>Update</h4>
<p>GET: <a href="http://192.168.5.1/d3dapi/update/status">/update/status</a></p>
<p>POST: <a href="http://192.168.5.1/d3dapi/update/download">/update/download</a></p>
<p>POST: <a href="http://192.168.5.1/d3dapi/update/install">/update/install</a></p>
<p>POST: <a href="http://192.168.5.1/d3dapi/update/clear">/update/clear</a></p>
