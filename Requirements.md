## Performance/System Requirements
The software shall run on a Raspberry Pi 2, model B

The software may run on mainline Debian, without the wireless Arduino link

The software may run on other devices that support the Linux spidev interface

The Arduino software shall run on Arduinos.

The software shall ensure that long blocking subscribers and publishers will not
interfere with other subscribers and publishers.

## Functional
The software shall provide mechanisms for both publishing events and subscribing
to events

An event shall consist of a unique UTF string identifier, and optionally other
data

The other event data shall be serialized to fit into a byte array.

The other event data may be serialized in JSON or protocol buffer form

A publisher shall be capable of accepting the buffer published by any event it
subscribes to.

The software shall provide a web interface to manage and create new publishers
and subscribers

The software shall be capable of linking subscribers and publishers

The software shall be responsible for ensuring that publishers and subscribers
are started and run, either continuously, or at a user specified interval.
