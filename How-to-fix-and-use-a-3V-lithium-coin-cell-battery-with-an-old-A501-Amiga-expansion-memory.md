### How to fix and use a 3V lithium coin cell battery with an old A501 Amiga expansion memory

Like most A501 memory expansions the battery acid had leaked onto the board and the nasty cadmium had start eating away on the copper.

Cleaning:

Remove affected components, desolder, and clean board with Isopropanol (a.k.a. Isopropyl alcohol or 2-propanol), scraping with a flat screwdriver until clean. Don't be shy using that Isopropanol. You don't want to leave any residues of the cadmium on the board.

***

Since we are going to use a 3V non-rechargeable lithium coin cell battery we need to block the recharging current from flowing to the coin cell. We do that by replacing the R913 resistor with a _1N4148 DO-35 100V_ diode with the Anode connected to the Battery's positive terminal.

***

More about this circuit and the diode mod on my thread on the EAB-forum:<br />
http://eab.abime.net/showthread.php?t=98373

<a href="images/howto_amiga_a501/a501_pic1.jpg">
<img src="images/howto_amiga_a501/a501_pic1.jpg" width="202" height="151">
</a>
<a href="images/howto_amiga_a501/a501_pic2.jpg">
<img src="images/howto_amiga_a501/a501_pic2.jpg" width="202" height="151">
</a>
<a href="images/howto_amiga_a501/a501_pic3.jpg">
<img src="images/howto_amiga_a501/a501_pic3.jpg" width="202" height="151">
</a>
<a href="images/howto_amiga_a501/a501_pic4.jpg">
<img src="images/howto_amiga_a501/a501_pic4.jpg" width="202" height="151">
</a>
<a href="images/howto_amiga_a501/a501_pic5.jpg">
<img src="images/howto_amiga_a501/a501_pic5.jpg" width="202" height="151">
</a>
<a href="images/howto_amiga_a501/a501_pic6.jpg">
<img src="images/howto_amiga_a501/a501_pic6.jpg" width="202" height="151">
</a>
<a href="images/howto_amiga_a501/a501_pic7.jpg">
<img src="images/howto_amiga_a501/a501_pic7.jpg" width="202" height="151">
</a>
<a href="images/howto_amiga_a501/a501_pic8.jpg">
<img src="images/howto_amiga_a501/a501_pic8.jpg" width="202" height="151">
</a>
<a href="images/howto_amiga_a501/a501_pic9.jpg">
<img src="images/howto_amiga_a501/a501_pic9.jpg" width="202" height="151">
</a>
<a href="images/howto_amiga_a501/a501_pic10.jpg">
<img src="images/howto_amiga_a501/a501_pic10.jpg" width="202" height="151">
</a>
<a href="images/howto_amiga_a501/a501_pic11.jpg">
<img src="images/howto_amiga_a501/a501_pic11.jpg" width="202" height="151">
</a>
<a href="images/howto_amiga_a501/a501_pic12.jpg">
<img src="images/howto_amiga_a501/a501_pic12.jpg" width="202" height="151">
</a>

***

Now with the area cleaned up, time to replace with some new fresh components. Just solder them on there and make sure the tantalum cap bends away from the battery holder

<a href="images/howto_amiga_a501/a501_pic13.jpg">
<img src="images/howto_amiga_a501/a501_pic13.jpg" width="202" height="151">
</a>
<a href="images/howto_amiga_a501/a501_pic14.jpg">
<img src="images/howto_amiga_a501/a501_pic14.jpg" width="202" height="151">
</a>
<a href="images/howto_amiga_a501/a501_pic15.jpg">
<img src="images/howto_amiga_a501/a501_pic15.jpg" width="202" height="151">
</a>
<a href="images/howto_amiga_a501/a501_pic16.jpg">
<img src="images/howto_amiga_a501/a501_pic16.jpg" width="202" height="151">
</a>
<a href="images/howto_amiga_a501/a501_pic17.jpg">
<img src="images/howto_amiga_a501/a501_pic17.jpg" width="202" height="151">
</a>

***


Now time to make sure we get the correct voltages with the new components in place:

* before R911: 11.94V
* before D912 (after R911): 5.77V
* RTC Vdd: 5.21V (after D912, Machine Powered ON)
* RTC Vdd: 2.78V (Machine Powered OFF, RTC powered only by battery)

<a href="images/howto_amiga_a501/a501_pic18.jpg">
<img src="images/howto_amiga_a501/a501_pic18.jpg" width="202" height="151">
</a>
<a href="images/howto_amiga_a501/a501_pic19.jpg">
<img src="images/howto_amiga_a501/a501_pic19.jpg" width="202" height="151">
</a>
<a href="images/howto_amiga_a501/a501_pic20.jpg">
<img src="images/howto_amiga_a501/a501_pic20.jpg" width="202" height="151">
</a>
<a href="images/howto_amiga_a501/a501_pic21.jpg">
<img src="images/howto_amiga_a501/a501_pic21.jpg" width="202" height="151">
</a>
<a href="images/howto_amiga_a501/a501_pic22.jpg">
<img src="images/howto_amiga_a501/a501_pic22.jpg" width="202" height="151">
</a>

***

That's all folks