# Smart Variac

When the time came to buy a variable autotransformer, I found a fun one with an AC motor that drives the voltage adjustment shaft. It was then that I came up with the idea: having a variac connected to Home Assistant would be fun. Later, it also proved useful for powering devices that could explode, which is best done from a distance by sending a WiFi command.

The controller in this project is a generic four-relay board with an ESP12F module. To make firmware development as easy as possible, I decided to use ESPHome, which also allows for seamless integration with Home Assistant. Out of the four relays, three are used to drive the voltage adjustment motor left or right and control the output switch. It also features a ZMPT101B-based voltage meter to display the current output setting.

In the end, building this was fun!

![](./img/device.jpg)
