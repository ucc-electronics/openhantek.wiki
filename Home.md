# Welcome to the University of Cape Coast Openhantek Wiki!
This is an attempt to make OpenHantek work on the Hantek6022BE USB digital storage Oscilloscope (DSO).
Openhantek was originally developed by Oliver Haag for the more expensive Hantek DSO series 2000 and 5000. The software provided a complete graphical user interface based on Qt-4 and an openGL plot widget to display the scope traces. Later the program was ported to QT-5 and attempts were made to integrate the Hantek60222BE.
The Hantek6022BE is a very cheap dual channel DSO with 20 MHz bandwidth (max 48 MHz sampling frequency). Even though this scope is extremely simple and it will not fulfil requirements of an average electronics engineer it is still useful to look at signals coming e.g. from embedded systems where signals are usually slow and often only digital signals need to be observed.
Here is a photo of the hardware we are talking about:
<br>
![photo of Hantek6022be](https://github.com/ucc-electronics/openhantek/blob/openGLfor6022be/doc/Hantek6022be.png)
## Starting openhantek
When the program is started it will first setup the classe deviceList into which all known Hantek scope models are registered with their USB VendorId and ProductId. When "updating" the deviceList the USB bus is checked for these Ids and all connected devices are extracted. Then a deviceDialog class is called. If no known scopes have been found the program prints a list of all known devices and it proposes to connect a demo device, which can be used for testing. This device generates a sine wave of +- 1V and a rectangular wave of 0..1V with a frequency of 1 kHz. These can be used to test if the scope behaves as expected if the timebase or the gains are changed.
Here de device dialog of no scopes have been found:
<br>
![deviceDialog when no scope is connected](https://github.com/ucc-electronics/openhantek/blob/openGLfor6022be/doc/startupNoScope.png)
<br>
If a scope has been found then the device dialog checks if the firmware has been loaded and it has a button to perform a firmware download. Once a scope with valid firmware has been found we can connect to this scope and control it with the openhantek GUI. 
![device dialog with scope connected](https://github.com/ucc-electronics/openhantek/blob/openGLfor6022be/doc/startScopeConnected.png) 
<br>
## Connecting to a device
When connecting to a device a device class is created which can either be a hantek6022 class or a dummy device both of which are subclasses of baseDevice. The device classes contain the specifications of their capabilities (possible timebase, sampling rates provided, possible hardware gains) and their have their current settings associated, which of course depend on their capabilities. During the connection process a new data creation thread is started which in case of the real scope will get current traces from the hardware and in case of the dummy scope will calculate the sine and rectangular wave. The data array mixes data from channel 1 and channel 2 of the scope such that all even indexes contain trace data from channel one while the odd indexes have channel 2 data. This is disentangled by the "processData" function which separates them into 2 _sample_ arrays.
Then the dataAnalyser is started which again has its own thread to analyse the data, calculate the maths channels as well as Fourier transform and which prepares the data for plotting.
## The Demo Device
As already mentioned the demo device generates a sine wave and a rectangular wave with +-1V and 0..1V pulse height and a frequency of 1 kHz. The plot must the reflect the settings of the scope such that e.g with 500mV/div gain setting the rectangular signals spans 2 vertical divisions. The same is valid for the time base: In case we are set for 500us/div the rectangular wave must span 2 horizontal divisions. The scope plot has a range of -5 to +5 in horizontal and -4 to +4 in vertical.
This can be seen in the following screen dump:
![demo device at 500 us](https://github.com/ucc-electronics/openhantek/blob/openGLfor6022be/doc/demoDevice500us.png)
## The Math channel
With the math channel the data from channel 0 and channel 1 can be added or subtracted from each other. The original code simply adds or subtracts the raw data without taking into account the gain settings, which produces wrong results when the hardware gains of the two channels are different. In addition the gain of the math channel is not taken into account. 
To correct this problem we first normalize the channel data before doing the mathematical operation. Then each data value is multiplied with the factor defined in the gain settings of the math channel. Now the result does not change when the gain settings of one of the physical channels is modified.