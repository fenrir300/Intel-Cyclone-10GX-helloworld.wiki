How to make a counter to make the LED to blink.
The counter is needed to use the clock but the clock a frequens that humen eyes can't follo, the counter count and send the signal after a certain count is reacht and it do this multipel times. Its basicli a loop to send signal after a certain cout is reachd and it do this again and again.

You need to make a new symbol tool. To do it you need to open Libari, Basic funkions, aritmetic, LPM-counter.

![](https://github.com/fenrir300/Intel-Cyclone-10GX-helloworld/blob/master/doc/images/Unbenannt.PNG)

You need to change the channel from somthink (_I did forgot from how mani bits_) to 32 bits.
Next.next.next

![](https://github.com/fenrir300/Intel-Cyclone-10GX-helloworld/blob/master/doc/images/%231.PNG)

![](https://github.com/fenrir300/Intel-Cyclone-10GX-helloworld/blob/master/doc/images/%232.PNG)

![](https://github.com/fenrir300/Intel-Cyclone-10GX-helloworld/blob/master/doc/images/%233.PNG)

Finisht
Nexts step inklude the counter in the block-diagramm and connect it do a LED

![](https://github.com/fenrir300/Intel-Cyclone-10GX-helloworld/blob/master/doc/images/%234.PNG)

Its on the bottom of the diagramm. 
next step is to ad the clockto the counter as a input connect it do the counter and don't connect the buss from 
the counter to the LED but draw it out name it sam as the output from counter and make