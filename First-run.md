

STEP 1 - CREATE GWT PROJECT
-------------------------------------------------------------------------------

From Menu: 
<code>New->Project->Web Application Project</code>

Project Name:
<code>HCGXTTest</code>

Package: <code>org.samples.hcgxt</code>

Check that the following flag is *ENABLED*: <code>"Generate project sample code"</code>
	
STEP 2 - PROJECT STRUCTURE
-------------------------------------------------------------------------------

The project structure (on the filesystem) will be of this form.
<pre>
HCGXTTest
|- src
	|- org.samples.hcgxt
		|- HCGXTTest.gwt.xml
	|- org.samples.hcgxt.client
		|- ... 				(GreatingService...)
		|- HCGXTTest.java
	|- org.samples.hcgxt.server
	|- org.samples.hcgxt.shared
|- test (*can be removed*)
|- war
	|- WEB-INF/
	|- hcgxttest/ 			(will appear after first deploy)
	|- HCGXTTest.css
	|- HCGXTTest.html
</pre>

STEP 3 - DOWNLOAD REQUIRED FILES
-------------------------------------------------------------------------------	

1. Download the *Sencha Ext-GWT (GXT)* version according to your licence.
(For GPL version refer to this link: https://www.sencha.com/legal/gpl/)

1. Download the *Highcharts-JS* packet from:
http://www.highcharts.com/download

1.	Download the latest version of *highcharts-gxt* adapter from github repository
https://github.com/strollo/highcharts-gxt-bin

> highcharts-gxt versioning notation:
* The branches are numbered accoding to the major release of 
			gxt.highcharts.highcharts-gxt
		so the version 4.4.1 for example corresponds to:
			gxt 			-> 4.x
			highcharts		-> 4.x
			highcharts-gxt	-> 1 (incremental on the majors)


STEP 4 - PUT DOWNLOADED FILES IN THE PROJECT
-------------------------------------------------------------------------------	
Inside the path:
	HCGXTTest/war/hcgxttest
create a directory highcharts/js and here inside put:
	- all the js content of highcharts packet
	- gxt-adapter.js taken from the highcharts-gxt distribution
so that it appears like:

<pre>
|- war
	|- hcgxttest 
		|- js
			|- adapters/
			|- modules/
			|- themes/
			|- gxt-adapter.js
			|- highcharts.js
</pre>