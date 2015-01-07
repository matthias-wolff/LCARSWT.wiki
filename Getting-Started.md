####1. Download the demo####
[Download](https://sourceforge.net/projects/lcars-wt) the latest ZIP archive for your platform. In it you'll find a JAR file named <tt>lcarswt-&lt;version&gt;.&lt;platform&gt;.jar</tt> and a folder containing third party libraries LCARSWT depends on.

####2. Get the proper fonts####
The authentic LCARS look largely depends on that typical ultra-narrow font&mdash;Compacta LT Light. However, for legal reasons I cannot include it in the download package.

The original font used by LCARS panels is Compacta LT Light. It can be purchased from http://fonts.com or other font vendors. Alternatively you can use Swiss911 UCm BT which - to my knowledge - is available for free. The best display is achived when both fonts are installed (Compacta looks better for large text and Swiss911 is more legible for small text; the program will choose automatically).

####3. Start the demo####
Extract the ZIP archive and double-click the <tt>lcarswt-&lt;version&gt;.&lt;platform&gt;.jar</tt>. To start from the command prompt first change to the folder you unzipped the download in. Then type

    java -jar lcarswt-<version>.<platform>.jar
    

To start a particular panel, type

    java -jar lcarswt-<version>.<platform>.jar --panel=<classname>
    

where <tt>&lt;classname&gt;</tt> can be one of the following:

<tt>&lt;classname&gt;</tt> | Description
--- | ---
<tt>de.tucottbus.kt.lcars.util.ShowcasePanel</tt> | Showcase for GUI elements and color schemes
<tt>de.tucottbus.kt.lcarsx.al.AudioLibraryPanel</tt> | Audio player demo. If you want to listen to you own MP3s rather than to my little demo, use the additional command line option <tt>--musiclib=&lt;absolutepath&gt;</tt>
<tt>de.tucottbus.kt.lcarsx.wwj.WorldWindPanel</tt> | World Wind demo featuring a "live" view from ISS
<tt>de.tucottbus.kt.lcars.padd.WorldClockPanel</tt> | A demo for PADDs (or in ancient language: tablets :)

There are further command line options. Enter

    java -jar lcarswt-<version>.<platform>.jar --help

for the complete list.
