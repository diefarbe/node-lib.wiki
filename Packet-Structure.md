uint16 is all little endian

| Index | Type | Name | Description
|:----------:|-------------|-------------|-------------|
|0||Unknown|
|1| uint8 | Packet Type | The type of packet, 0x28 for light
|2|       | Unknown     |
|3| uint8 | Channel | RGB channel
|4| uint8 | Unknown | With this set to 0x00 we don't get any changes...
|5| uint8 |Key Identifier| Determines which portion of the keyboard to light up
|6| uint8 | Effect Id | 0x00 = off, 0x02 = start animation
|7-8| uint16 | Up Maximum Level | This is the lowest level that the color can reach.
|9-10| uint16 | Up Increment | Seems to be the default animation time with 0x01 ~ 1 second, 0x02 ~1.8 seconds, and 0x03 2.6 seconds and so on. ``` /* animation speed; 0x00 = slowest, 0xFF = fastest */ ``` |
|11-12| uint16 | Up Increment Delay | 
|13-14| uint16 | Up Hold Level | A Color
|15-16| uint16 | Up Hold Delay | In order for a transition to happen, you must specify delay
|17-18| uint16 | Down Minimum Level | This is the lowest level that the color can reach.
|19-20| uint16 | Down Decrement
|21-22| uint16 | Down Decrement Delay
|23-24| uint16 | Down Hold Level |  A Color
|25-26| uint16 | Down Hold Delay | In order for a transition to happen, you must specify delay
|27-28| uint16 | Start Delay| Delays the changes from the time of apply, 100 = 1 second NOT MILLISECONDS
|29-30| uint16 | Reserved
|31-32| uint16 | Effect Flag | Not much is known about this one yet...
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