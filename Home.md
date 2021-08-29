## Pinouts

| DYP-A01     | Raspberry Pi |
| ----------- | ------------ |
| Red (5V)    | 4 (5V)       |
| Black (GND) | 6 (GND)      |
| Green (RX)  | -            |
| White (TX)  | 8 (RX)       |

According to the data sheet:

> ... when the lead wire “RX” is hung in air or input high level, sensor will output according to the processing value, which data is more stable and the response time is about 300-500ms

Tx (Transmit) and Rx (Receive) are relative terms. What is Tx for the sensor is Rx for the processor.

## Serial ports on Raspberry Pi

```elixir
# Check config
cat "/boot/config.txt"

ls "/dev"
```

```yml
# rpi0:
- UART: "ttyAMA0"
- USB: ??? # Does not seem to work by default

# rpi4:
- UART: "ttyS0"
- USB: "ttyUSB0"
```

## USB to TTL Serial Cable

https://www.adafruit.com/product/954

## Resources

- [Data sheet](https://cdn-shop.adafruit.com/product-files/4664/4664_datasheet.pdf)
- [Adafruit catalog](https://www.adafruit.com/product/4664)
- [The config.txt file | Raspberry Pi documentation](https://www.raspberrypi.org/documentation/computers/config_txt.html)
