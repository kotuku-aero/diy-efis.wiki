The CanFly connector is a 9 pin D connector.  On devices, it is a male connector.  Daisy Chain Cables are female.

Each end of the daisy-chain require a 120 ohm termination resistor.  The Can Bus operates at 125 kbit/sec.

The cable (over short distances) works fine with low cost screened USB cable.  However since most CanFly devices can be powered from the 4 wire bus care must be used to ensure the cable current capacity is not exceeded. The following table assumes the USB color coding

| Pin | Function | Segment | Color |  Notes |
|-----|----------|---------|-------|--------|
|  1  | Power    |   A     |  Red  | 12/24v power (min 9v, max 36v) |
|  2  | CANL     |   A     | Green |        |
|  3  | Screen   |   A     |       | The screen is only connected at the A cable end |
|  4  | CANH     |   A     | White |        |
|  5  | Gnd      |   A     | Black |        |
|  6  | Gnd      |   B     | Black |        |
|  7  | CANH     |   B     | White |        |
|  8  | CANL     |   B     | Green |        |
|  9  | Power    |   B     | Red   |        |

Internally on devices the male connector will be wired as:

![CanFly Connector](https://github.com/kotuku-aero/diy-efis/blob/master/resources/CanFlyConnector.PNG "CanFlyConnector")
