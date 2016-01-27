Raspberry Pi master, using spidev to talk to the nRF24L01(+), Arduino using SPI to talk to the nRF24L01(+). the nRF24L01(+) chips will be used for communication between the Arduinos and Raspberry Pi.

Mesh can probably be handled by this library: http://tmrh20.github.io/RF24Mesh/
- Seems to provide a nice mesh interface, handles all the association/disassociation, routing, and forwarding of network packets
- Note: could have an issue with reboot. Might want to modify it so that I can burn the addresses into the Arduino at creation time.