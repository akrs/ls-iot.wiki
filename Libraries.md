Raspberry Pi master, using spidev to talk to the nRF24L01(+), Arduino using SPI to talk to the nRF24L01(+). the nRF24L01(+) chips will be used for communication between the Arduinos and Raspberry Pi.

Mesh can probably be handled by this library: http://tmrh20.github.io/RF24Mesh/
- Seems to provide a nice mesh interface, handles all the association/disassociation, routing, and forwarding of network packets
- Note: could have an issue with reboot. Might want to modify it so that I can burn the addresses into the Arduino at creation time.
 - The library provides tools to mitigate that.

System design tbd

### Initial plan:
My initial idea is to use RabbitMQ as a sort of message passing platform. There will be publishers and clients, and RabbitMQ queues will connect the two. This has the advantage of being an elegant model. It would force all publisher modules to be able to export what triggers they can provide, and then force each client module to take in a list of triggers they can subscribe to. I also need to build some kind of library for dynamically starting and stopping modules on the fly. (probably my own subprocess thing. Basically setup a new python process using multiprocessing, and then spawn a process within that. I'll have to check how much resources this eats up though. I only have a small machine.)
