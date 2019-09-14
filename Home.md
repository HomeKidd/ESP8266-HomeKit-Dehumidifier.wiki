# Welcome to the ESP8266 HomeKit  Dehumidifier wiki!

[![Donate](https://img.shields.io/badge/Donate-PayPal-green.svg)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=CEYEK69ZYG69S&source=url)<br/>

[![Instagram URL](https://img.shields.io/twitter/url/https/www.instagram.com/homekidd?label=Follow&logo=instagram&style=social)](https://www.instagram.com/homekidd) [![FaceBook URL](https://img.shields.io/twitter/url/https/www.facebook.com/HomeKiid?label=Like&logo=facebook&style=social)](https://www.facebook.com/HomeKiid) [![YouTube URL](https://img.shields.io/twitter/url/https/www.youtube.com/channel/UCkqC_6j1uyYVv7SO3jPe7KA?label=Follow&logo=youtube&style=social)](https://www.youtube.com/channel/UCkqC_6j1uyYVv7SO3jPe7KA)

------



## Basic information

This project is based on ESP8266 modul and a [cheap dehumidifier](http://s.click.aliexpress.com/e/tGcFLHT6) that can be found on AliExpress!
The Dehumidifier that compatible with this project:</br>

<a href="http://s.click.aliexpress.com/e/tGcFLHT6">
<img border="0" alt="" src="https://github.com/HomeKidd/ESP8266-HomeKit-Dehumidifier/raw/master/images/Mini-Dehumidifier2.jpg" width="350">
</a> </br></br>

<img src="https://github.com/HomeKidd/ESP8266-HomeKit-Dehumidifier/raw/master/images/IMG_6373_small.png" width="450"/> </br></br>

### The theory of working

These type of Dehumidifiers using [thermoelectric cooling](https://en.wikipedia.org/wiki/Thermoelectric_cooling) aka Peltier cooling. The system is very easy to build and only uses a few common components. </br></br> The dehumidifiers works fairly simple: the Peltier chip [TEC1-12706](http://s.click.aliexpress.com/e/CChpHVfi) has two plates — one cold and the other hot. Between the plates, there are several thermocouplers connected together.  When an electric current is run through it, one side will heat up, while the other side will be cold. This temperature difference -- which can reach a maximum of 67 degrees Celsius (152.5 Fahrenheit) -- will cause the moisture in the air to condense. The Peltier Cooler requires a beefy heatsink/fan combination at the hot plate to cool the TEC chip and an additional aluminium heatsink — at the cold plate — is also essential. With the rigidly mounted heatsinks be sure to use great [thermal paste](http://s.click.aliexpress.com/e/qtJFtghE)!
 The condensation forms on the outer surface of an aluminium heatsink that is connected to colder side of the element, thus generating drops of water that can be collected in the tank.</br></br>

<img src="https://raw.githubusercontent.com/HomeKidd/ESP8266-HomeKit-Dehumidifier/master/images/TEC1-12706.jpg" width="450"/> </br></br>
------
[![paypal](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=CEYEK69ZYG69S&source=url)<br/>