# Working with UART + µDMA

In this wiki I will try to explain the way I’ve implemented this system.

### Typical use of FIFO and Data Register

UART peripheral have a 16X8 Rx FIFO, that we can say that is a hardware implemented circular buffer. There is a Tx FIFO too, but let’s focus on Rx firstly.

The data that arrives on Rx FIFO is read byte-per-byte through UART Data Register (For UART0, its register location is 0x4000.C000). Having said that, when reading process from Data register occurs, UART buffer automatically “delete” that data from FIFO, leaving more room to receive the next data.

![Figure_1.png](https://github.com/LincolnUehara/uDMAonTM4C123/blob/master/doc/Figures/Figure_1.png)

If every character that arrives at FIFO triggers an interrupt, it could result an inefficient system where the microcontroller has to pause or give some attention to every single character that arrives.

So, the code that I’ve wrote uses the synergy between FIFO, µDMA and some flags.

### µDMA helping microcontroller

I’ve set trigger level and µDMA arbitrary size at 8 bytes. In other words, every time FIFO buffer accumulates more than 8 bytes in its buffer, it will trigger automatically µDMA controller, that will transport 8 bytes to a software buffer. When the transportation is done, µDMA will send an interrupt to UART register.

![Figure_2.png](https://github.com/LincolnUehara/uDMAonTM4C123/blob/master/doc/Figures/Figure_2.png)

If there is more data to be transported, but is less than 8 bytes (that is the number of bytes needed to trigger µDMA), then the Rx time-out interrupt will notify microcontroller that there is data on FIFO buffer. Then the microcontroller will read the data through UART Data register until there is no more data on buffer. 

It is important to highlight that µDMA will only notify microcontroller when 8 bytes was transported. That is to say, the microcontroller could hold other activities during this time. But how much time?

### How much time microcontroller have for priorities?

Let’s suppose that for every UART’s char (8 bits) has additional start and stop bits, arising to 10 bits. To reach the FIFO trigger level it will need up to 80 bits. If we configure the UART transmission to 115200 bps, we have:

![eq_1.png](https://github.com/LincolnUehara/uDMAonTM4C123/blob/master/doc/Figures/eq_1.png)

If Tiva TM4C123 is running at 80 MHz, we have:

![eq_2.png](https://github.com/LincolnUehara/uDMAonTM4C123/blob/master/doc/Figures/eq_2.png)

This means that Tiva can hold almost 56 thousand assembly instructions while the arriving data is filling FIFO until its trigger level (there is an additional time of µDMA transporting time).

If some activity is more important than treating UART interrupt, the microcontroller can hold almost another 55,555 instructions before do something about those 8 bytes from software buffer. Problems starts to occur when this time is surpassed; FIFO starts to overwrite data, since it is a circular buffer.