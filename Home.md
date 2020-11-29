# Purpose
Explain how to use AntMiner control boards (specifically the BM66456A) for general purpose FPGA development.

# Pinout

## Flash
The chip is a 29f2g08abaea (https://www.micron.com/-/media/client/global/documents/products/data-sheet/nand-flash/20-series/2gb_nand_m29b.pdf) 8 Gb (not GB!) flash.

### Pins

Flash Pin / FPGA Pin
CE#(9)    / E6
CLE(16)   / D8
IO0(29)   / A6
IO1(30)   / A5
IO2(31)   / B7*
IO3(32)   / E8
IO4(41)   / B5
IO5(42)   / E9
IO6(43)   / C6
IO7(44)   / D9
RB#(7)    / C5
RE#(8)    / D5
WE#(18)   / D6*
WP#(19)   / A7

