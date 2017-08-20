## Stream
|Byte Start|Length|Description|
|---|---|---|
|0|1|Informs how many packets to expect|
|1|6|Mac Address|
|(p*88)+7|88|The p packet|

## Packet
|Byte Start|Length|Description|
|--|--|--|
|0|4|Sensor Type|
|4|4|Offset for time logging|
|n+8|8|Each of the readings as a double up to 10 readings|