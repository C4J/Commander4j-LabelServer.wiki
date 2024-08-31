Wiki has now moved to [Commander4j Wiki](https://wiki.commander4j.com/index.php?title=LabelServer4j)

LabelServer is a module of [Commander4j](https://github.com/C4J/Commander4j/wiki) which is designed to send data provided by Commander4j to external Labellers via a script which is just plain text. The script can contain specific printer commands and or data in whatever combination is needed. Therefore the application can accomodate a variety of printer types. 

It shares a lot with the [AutoLab4j](https://github.com/C4J/Commander4j-AutoLab/wiki) module but has some important differences as well.

Rather than replicate wiki pages across the multiple Commander4j modules - some of the links will take to the relevant wiki page of the referenced program.

AutoLab4j is designed to send data when requested via a Modbus signal and is intended to generate a unique SSCC on each request. This makes the AutoLab4j program more suitable for [Pallet Label Printing](https://github.com/C4J/Commander4j/wiki/Pallet-Label).

The LabelServer application will send data to a labeller when an operator has assigned an order to a production line within the Commander4j application. This is more suitable for [Case/Tray Label Printing](https://github.com/C4J/Commander4j/wiki/Case-Label) where the data remains the same (no SSCC).

You should refer to the documentation on [Production Lines & Labellers](https://github.com/C4J/Commander4j/wiki/Production-Lines-%26-Labellers
)

