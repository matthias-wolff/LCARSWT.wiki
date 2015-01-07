<!--[&gt; Summary](https://sourceforge.net/projects/lcars-wt)-->
#LCARS Widget Toolkit#

The LCARS widget toolkit supplies a pure Java API for programming graphical user interfaces in the Star Trek&trade; [LCARS](http://en.wikipedia.org/wiki/LCARS) look and feel. It is based on the [Abstract Window Toolkit (AWT)](http://en.wikipedia.org/wiki/Abstract_Window_Toolkit) and, partially, on the [Standard Widget Toolkit (SWT)](http://en.wikipedia.org/wiki/Standard_Widget_Toolkit).

##Getting Started##
####1. Download the demo####
[[download_button]] Download the ZIP archive for your platform. In it you'll find a JAR file named <tt>lcarswt-&lt;version&gt;.&lt;platform&gt;.jar</tt> and a folder containing third party libraries LCARS-WT depends on.

####2. Get the proper fonts####
The authentic LCARS look largely depends on that typical ultra-narrow font. However, for legal reasons I cannot include it in the download package.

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

##Programming an LCARS Panel##
####Workspace setup####

1. Check-out the project sources from <tt>https://github.com/matthias-wolff/LCARSWT.git</tt>
+ Build the project with MAVEN (additionally, all external libraries required for a manual build are contained in <tt>lcarswt-&lt;version&gt;.&lt;platform&gt;.jar</tt>)
+ Install the Compacta LT Light and/or the Swiss911 UCm BT fonts (see section "Fonts" above).

####Coding####
First: there is an LCARS screen (a virtual device running LCARS panels) and there are LCARS panels (graphical user interfaces running on LCARS screens). You do not need to care about the screen. You need to implement a panel which is straightforward: 

1. Derive a main panel class from <tt>de.tucottbus.kt.lcars.MainPanel</tt>.
+ Override the <tt>init()</tt> method to place your widgets on the panel. There are no layout managers, all widgets are placed at absolute panel coordinates (which are not necessarily identical to the screen coordinates). The logical size of a panel is 1920 x 1080 pixels by default. There is a choice of the following widgets: 
    * <tt>ERect</tt>: a (rounded) rectangle with label, 
    * <tt>EValue</tt>: a value display (large text) with an additional label, 
    * <tt>ELabel</tt>: a simple label, 
    * <tt>EElbo</tt>: the typical elbow-shaped widget with a label, 
    * <tt>ESector</tt>: a sector-shaped widget with a label, and 
    * <tt>EImage</tt>: a bitmap image.
* Widgets are first created and then added to the panel by invoking the <tt>Panel.add(...)</tt> method. All widgets can be styled through combinations of style bits, all defined as static fields in the <tt>de.tucottbus.kt.lcars.LCARS</tt> class. Groups of widgets can be placed in <tt>ElementContributors</tt>. There is a choice of predefined contributors (including an alphanumeric keyboard, a 2D position slider, a list, etc.) in the package <tt>de.tucottbus.kt.lcars.contributors</tt>. 
+ Add <tt>EEventListeners</tt> to the widgets to receive touch, hold, and other widget events. 
+ If you need to perform periodic GUI tasks, override <tt>fps1()</tt>, <tt>fps2()</tt>, <tt>fps10()</tt>, or/and <tt>fps25()</tt> which are called at the respective frame rate by the framework. You may, of course, also use timer tasks.
 
The simplest coding example is found in <tt>de.tucottbus.kt.lcars.util.ShowcasePanel</tt> which showcases the widgets and color schemes. Somewhat more complex examples are <tt>de.tucottbus.kt.lcars.AudioLibraryPanel</tt> and <tt>de.tucottbus.kt.lcars.padd.WorldClockPanel</tt> each featuring a full-scale application. <tt>de.tucottbus.kt.lcars.ge.GoogleEarthPanel</tt> is the most advanced example. It shows how to embed an SWT browser in the LCARS screen.

####Starting####
Run <tt>de.tucottbus.kt.lcars.LCARS.main(String[])</tt> and your new panel should occur in the panel selection dialog. You can also add a main method to your panel class and start your panel from there (see coding examples).

####Design####
There are no official design guidelines I know of. To "catch the spirit" I recomment visiting Adge Cutler's wonderful website http://www.lcars.org.uk which features a comprehensive collection of LCARS panels from all Star Trek&trade; series. 

