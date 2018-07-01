TODO

| Index | Type | Name | Description
|:----------:|-------------|-------------|-------------|
|0||NA|
|1| uint8 | Packet Type | The type of packet, 0x28 for light
|2|       | ???     |
|3| uint8 | Channel | RGB channel
|4| uint8 | Unknown | With this set to 0x00 we don't get any changes...
|5| uint8 |Key Identifier| Determines which portion of the keyboard to light up
|6| uint8 | Effect Id | 0x00 = off, 0x02 = start animation
|7-8| uint16 | Up Maximum Level | A Color
|9-10| uint16 | Up Increment | Seems to be the default animation time with 0x01 ~ 1 second, 0x02 ~1.8 seconds, and 0x03 2.6 seconds and so on. ``` /* animation speed; 0x00 = slowest, 0xFF = fastest */ ``` |
|10| Seems to be a multiplier for byte 9. A modifier of 0x01 ~4.4,  0x02 2.38, 0x03 ~ 1.62 - EX: If you want an animation time of 5 seconds you would set byte 09 to 0x06 (~5.3seconds) with a multiplier of 0.94 (0x06 in byte 10) |
|11| Seems to change the default 'step width' width which the color gradients raises. However, it shortens the animation extremely. |
|12| Some kind of a waiting time between the color gradient raise of byte 11. Appears to be like a sleep or something. |
|13| Color - Fade from |
|14||
|15||
|16||
|17||
|18||
|19||
|20||
|21||
|22||
|23||
|24||
|25||
|26||
|27|uint16|Start Delay| Delays the changes from the time of apply, 100 = 1 second NOT MILLISECONDS
|28||
|29||
|30||
|31||
|32||
|33||
|34||
|35||
|36||
|37||
|38||
|39||
|40||
|41||
|42||
|43||
|44||
|45||
|46||
|47||
|48||
|49||
|50||
|51||
|52||
|53||
|54||
|55||
|56||
|57||
|58||
|59||
|60||
|61||
|62||
|63||