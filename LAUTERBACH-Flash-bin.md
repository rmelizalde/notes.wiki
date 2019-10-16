From Lauterbach command line console:

SYStem.Option WDTSUS OFF
do arch/tricore/flash/tc38x "PREPAREONLY"
flash.program ALL
data.load.binary file.bin 0xA0000000--0xA1000000
flash.program off
