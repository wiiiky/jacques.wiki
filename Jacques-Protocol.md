##Introduce

Jacques Protocol(JP for short) is a very simple application protocol for packaging TCP stream.
Of course it's based on [TCP](https://en.wikipedia.org/wiki/Transmission_Control_Protocol).

###Segment stucture
A JP package is divided into two segments. The first one is header, and the second one is the real payload data.

    JP Package: [header | payload ]

The header is fixed 4 bytes long, which identifies the length of payload.

    Header Segment: [byte1 | byte2 | byte3 | byte4]

The length of payload is calculated by ***byte1<<24+byte2<<16+byte3<<8+byte4***.

The payload is a byte stream, which can contain any byte.

###Check
In practise, assume **plen** is the real payload length, **hlen** is the length that header identifies.

*    **plen == hlen**
     >   This is a good package. Enjoy yourself.

*    **plen > hlen**
    >    The first hlen bytes of payload should be used as payload of this package. And the rest is treated as data of next package.

*    **plen < hlen**
    >    This package is broken, and there must be something wrong. As the payload of package may be recevied by multiple [read](https://en.wikipedia.org/wiki/Read_%28system_call%29). So before plen < hlen is declared, you must have waited enough time or EOF is received.