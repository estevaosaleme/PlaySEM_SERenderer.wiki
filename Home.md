**Welcome to the PlaySEM SE Renderer wiki!**

SE Renderer is multi-platform tool for transformation of sensory effects metadata (MPEG-V format) in commands for operating the actuators, conveying information from the virtual world to the real world. It is the central component of PlaySEM architecture and can be reused with others Media Players or applications, requiring an adaptation for UPnP communication.

Demo videos are available at: https://youtu.be/aka4jBZcoKk (Full PlaySEM) and http://youtu.be/a5QPsB2zKpk (SE Renderer with Interactive application)

Related paper: http://dx.doi.org/10.1145/2820426.2820450

**PlaySEM SE Renderer**
![PlaySEM SE Renderer](https://github.com/estevaosaleme/PlaySEM_SERenderer/blob/master/docs/PlaySEM_SERenderer_Interface.png)

**PlaySEM Architecture**
![PlaySEM Architecture](https://github.com/estevaosaleme/PlaySEM_SEVideoPlayer/blob/master/docs/PlaySEM_conceptual_architecture.png)

**Pre-requisites:**
* Java 1.7 or greater (http://www.java.com/en/download)
* RXTX library (http://rxtx.qbang.org/wiki/index.php/Installation or http://www.agaveblue.org/howtos/Comm_How-To.shtml). Not required for emulation.

**Running:**
* [Download](https://github.com/estevaosaleme/PlaySEM_SERenderer/releases) last release
* Uncompress PlaySEM_SERenderer_< version >.zip
* `java -jar PlaySEM_SERenderer.jar -Dcom.sun.xml.internal.bind.v2.runtime.JAXBContextImpl.fastBoot=true`

**Configuration (config.properties):**<br />
`### PlaySEM SE Renderer - Settings`<br />
`# Enable console for simulation of devices. This option disables communication with real devices.`<br />
`emulateDevices=true`<br />
`# Show information about timeline processing in the console.`<br />
`debugMode=true`<br />
`# Specifies the serial port for communication with devices.`<br />
`serial_port=COM3`
<br />
***
Visit **PlaySEM SE Video Player** wiki at: https://github.com/estevaosaleme/PlaySEM_SEVideoPlayer/wiki<br />
Please report an application crash (or bug) via [issue tracker](https://github.com/estevaosaleme/PlaySEM_SERenderer/issues).