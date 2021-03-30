How to make your own Amiga db23 to vga-adapter


***
     DB23 female socket (towards Amiga side)

      3  RED     -->   Analog Red (75 Ohm)
      4  GREEN   -->   Analog Green (75 Ohm)
      5  BLUE    -->   Analog Blue (75 Ohm)
     11  /HSYNC  -->   Horizontal Sync (47 Ohm)
     12  /VSYNC  -->   Vertical Sync (47 Ohm)
     16  GND     ---   Video Ground for RED Analog
     17  GND     ---   Video Ground for GREEN Analog
     18  GND     ---   Video Ground for BLUE Analog
     19  GND     ---   Video Ground for CHV SYNC
     20  GND     ---   Video Ground
     23  +5V     -->   +5 Volts DC (100 mA max)

<a href="images/howto_amiga_diy_vga_adapter/Amiga_A500_A600_A1200_db23_pinout.jpg">
<img src="images/howto_amiga_diy_vga_adapter/Amiga_A500_A600_A1200_db23_pinout.jpg" width="465" height="436">
</a>

***
     DE15 female socket (HDD15).

      1  RED video
      2  GREEN video
      3  BLUE video
      5  GND Ground (HSync)
      6  GND RED_RTN Red return
      7  GND GREEN_RTN Green return
      8  GND BLUE_RTN  Blue return
     10  GND Ground (VSync)
     13  HSync Horizontal sync
     14  VSync Vertical sync

<a href="images/howto_amiga_diy_vga_adapter/300px-VGA_Port.png">
<img src="images/howto_amiga_diy_vga_adapter/300px-VGA_Port.png" width="300" height="147">
</a>

***

Connection diagram:

A Hex Schmitt Trigger Inverter (74HCT) is used for buffering the HV-Sync signals and a .01 uF ceramic decoupling cap between +5V and ground near the chip power supply pin.

      DB23                                VGA HDD15

      Red    (Pin 3)  ------------------- Red        (Pin 1)
      Green  (Pin 4)  ------------------- Green      (Pin 2)
      Blue   (Pin 5)  ------------------- Blue       (Pin 3)
      GND R  (Pin 16) ------------------- GND Red    (Pin 6)
      GND G  (Pin 17) ------------------- GND Green  (Pin 7)
      GND B  (Pin 18) ------------------- GND Blue   (Pin 8)
      GND HV (Pin 19) ------------------- GND HVSync (Pin 5,10)
      GND    (Pin 20) ------------------- GND for inverter chip and 
                                          .01 uF decoupling cap
                          |\     |\
      HSync  (Pin 11) ----| >o---| >o---- HSync (Pin 13)
                          |/     |/

                          |\     |\
      VSync  (Pin 12) ----| >o---| >o---- VSync (Pin 14)
                          |/     |/

      +5V    (Pin 23) ------------------- Power supply for
                                          inverter or buffer chip.

***

Since db23 d-sub female connectors are very rare, I will use a cheap d-sub db25 and cut it down to a 23 with a hacksaw.

<a href="images/howto_amiga_diy_vga_adapter/Amiga_DIY_db23_to_vga_adapter_pic1.jpg">
<img src="images/howto_amiga_diy_vga_adapter/Amiga_DIY_db23_to_vga_adapter_pic1.jpg" width="202" height="152">
</a>

***

Cut out a piece from a prototype board and solder on a decoupling capacitor .01 uF = 10nF <br />
I'm using a 16VDC 0402 here which is very small...You sneeze and it's gone forever!...You can use a 0603 or 0805 just as well if you find it easier to solder.

<a href="images/howto_amiga_diy_vga_adapter/Amiga_DIY_db23_to_vga_adapter_pic2.jpg">
<img src="images/howto_amiga_diy_vga_adapter/Amiga_DIY_db23_to_vga_adapter_pic2.jpg" width="202" height="152">
</a>

***

A Hex Schmitt Trigger Inverter (74HCT) is used for buffering the HVSync signals. I used a _M74HCT14B1R_ connected as follows. Unused inputs are not left floating but rather connected to the +5V here.

<a href="images/howto_amiga_diy_vga_adapter/Hex_Schmitt_Trigger_Inverter_74HCT.jpg">
<img src="images/howto_amiga_diy_vga_adapter/Hex_Schmitt_Trigger_Inverter_74HCT.jpg" width="150" height="84">
</a>

<a href="images/howto_amiga_diy_vga_adapter/Hex_Schmitt_Trigger_Inverter_74HCT14B.jpg">
<img src="images/howto_amiga_diy_vga_adapter/Hex_Schmitt_Trigger_Inverter_74HCT14B.jpg" width="383" height="281">
</a>

<a href="images/howto_amiga_diy_vga_adapter/Amiga_DIY_db23_to_vga_adapter_pic3.jpg">
<img src="images/howto_amiga_diy_vga_adapter/Amiga_DIY_db23_to_vga_adapter_pic3.jpg" width="152" height="114">
</a>

***

<a href="images/howto_amiga_diy_vga_adapter/Amiga_DIY_db23_to_vga_adapter_pic4.jpg">
<img src="images/howto_amiga_diy_vga_adapter/Amiga_DIY_db23_to_vga_adapter_pic4.jpg" width="202" height="152">
</a>
<a href="images/howto_amiga_diy_vga_adapter/Amiga_DIY_db23_to_vga_adapter_pic5.jpg">
<img src="images/howto_amiga_diy_vga_adapter/Amiga_DIY_db23_to_vga_adapter_pic5.jpg" width="202" height="152">
</a>
<a href="images/howto_amiga_diy_vga_adapter/Amiga_DIY_db23_to_vga_adapter_pic6.jpg">
<img src="images/howto_amiga_diy_vga_adapter/Amiga_DIY_db23_to_vga_adapter_pic6.jpg" width="202" height="152">
</a>
<a href="images/howto_amiga_diy_vga_adapter/Amiga_DIY_db23_to_vga_adapter_pic7.jpg">
<img src="images/howto_amiga_diy_vga_adapter/Amiga_DIY_db23_to_vga_adapter_pic7.jpg" width="202" height="152">
</a>
<a href="images/howto_amiga_diy_vga_adapter/Amiga_DIY_db23_to_vga_adapter_pic8.jpg">
<img src="images/howto_amiga_diy_vga_adapter/Amiga_DIY_db23_to_vga_adapter_pic8.jpg" width="202" height="152">
</a>
<a href="images/howto_amiga_diy_vga_adapter/Amiga_DIY_db23_to_vga_adapter_pic9.jpg">
<img src="images/howto_amiga_diy_vga_adapter/Amiga_DIY_db23_to_vga_adapter_pic9.jpg" width="202" height="152">
</a>
<a href="images/howto_amiga_diy_vga_adapter/Amiga_DIY_db23_to_vga_adapter_pic10.jpg">
<img src="images/howto_amiga_diy_vga_adapter/Amiga_DIY_db23_to_vga_adapter_pic10.jpg" width="202" height="152">
</a>
<a href="images/howto_amiga_diy_vga_adapter/Amiga_DIY_db23_to_vga_adapter_pic11.jpg">
<img src="images/howto_amiga_diy_vga_adapter/Amiga_DIY_db23_to_vga_adapter_pic11.jpg" width="202" height="152">
</a>
<a href="images/howto_amiga_diy_vga_adapter/Amiga_DIY_db23_to_vga_adapter_pic12.jpg">
<img src="images/howto_amiga_diy_vga_adapter/Amiga_DIY_db23_to_vga_adapter_pic12.jpg" width="202" height="152">
</a>
<a href="images/howto_amiga_diy_vga_adapter/Amiga_DIY_db23_to_vga_adapter_pic13.jpg">
<img src="images/howto_amiga_diy_vga_adapter/Amiga_DIY_db23_to_vga_adapter_pic13.jpg" width="202" height="152">
</a>
<a href="images/howto_amiga_diy_vga_adapter/Amiga_DIY_db23_to_vga_adapter_pic15.jpg">
<img src="images/howto_amiga_diy_vga_adapter/Amiga_DIY_db23_to_vga_adapter_pic15.jpg" width="202" height="152">
</a>
<a href="images/howto_amiga_diy_vga_adapter/Amiga_DIY_db23_to_vga_adapter_pic16.jpg">
<img src="images/howto_amiga_diy_vga_adapter/Amiga_DIY_db23_to_vga_adapter_pic16.jpg" width="202" height="152">
</a>
<a href="images/howto_amiga_diy_vga_adapter/Amiga_DIY_db23_to_vga_adapter_pic17.jpg">
<img src="images/howto_amiga_diy_vga_adapter/Amiga_DIY_db23_to_vga_adapter_pic17.jpg" width="202" height="152">
</a>
<a href="images/howto_amiga_diy_vga_adapter/Amiga_DIY_db23_to_vga_adapter_pic18.jpg">
<img src="images/howto_amiga_diy_vga_adapter/Amiga_DIY_db23_to_vga_adapter_pic18.jpg" width="202" height="152">
</a>
<a href="images/howto_amiga_diy_vga_adapter/Amiga_DIY_db23_to_vga_adapter_pic19.jpg">
<img src="images/howto_amiga_diy_vga_adapter/Amiga_DIY_db23_to_vga_adapter_pic19.jpg" width="202" height="152">
</a>
<a href="images/howto_amiga_diy_vga_adapter/Amiga_DIY_db23_to_vga_adapter_pic20.jpg">
<img src="images/howto_amiga_diy_vga_adapter/Amiga_DIY_db23_to_vga_adapter_pic20.jpg" width="202" height="152">
</a>
<a href="images/howto_amiga_diy_vga_adapter/Amiga_DIY_db23_to_vga_adapter_pic21.jpg">
<img src="images/howto_amiga_diy_vga_adapter/Amiga_DIY_db23_to_vga_adapter_pic21.jpg" width="202" height="152">
</a>
</a>
<a href="images/howto_amiga_diy_vga_adapter/Amiga_DIY_db23_to_vga_adapter_pic22.jpg">
<img src="images/howto_amiga_diy_vga_adapter/Amiga_DIY_db23_to_vga_adapter_pic22.jpg" width="202" height="152">
</a>
