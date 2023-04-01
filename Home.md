Welcome to the eBUS wiki!

### A two wire bus at 2400 Baud
* HIGH = 1 24Vmax - 23Vnorm - 15Vmin
* Low  = 0 12Vmax -  9Vnorm -  8Vmin
* 253 address:
> * Source 25 master
> * Destination 25 master & 203 slave
> * ! not 0xA9 or 0xAA (SYN)

### Telegrams:
* Master-Master
> 1. Source addres
> 1. Destination addres
> 1. Primary command
> 1. Secondary command
> 1. No. of data bytes
> 1. data bytes
> 1. 8-Bit CRC
> 1. Acknowledgement byte from Destination (0x00 ok or 0xff error)
> 1. End of message synchronisation symbol (SYN 0xAA)
* Master-Slave
> 1. Source addres
> 1. Destination addres
> 1. Primary command
> 1. Secondary command
> 1. No. of data bytes
> 1. data bytes
> 1. 8-Bit CRC
> 1. Acknowledgement byte from Destination (0x00 ok or 0xff error)
> 1. No. of data bytes from Destination
> 1. data bytes from Destination
> 1. 8-Bit CRC from Destination
> 1. Acknowledgement byte from Source (0x00 ok or 0xff error)
> 1. End of message synchronisation symbol (SYN 0xAA)
* Broadcast
> 1. Source addres
> 1. Destination addres (broadcast address 0xFE)
> 1. Primary command
> 1. Secondary command
> 1. No. of data bytes
> 1. data bytes
> 1. 8-Bit CRC
> 1. End of message synchronisation symbol (SYN 0xAA)
