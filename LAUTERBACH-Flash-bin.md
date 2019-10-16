From Lauterbach command line console:

SYStem.Option WDTSUS OFF

do arch/tricore/flash/tc38x "PREPAREONLY"

flash.program ALL

data.load.binary file.bin 0xA0000000--0xA1000000

flash.program off

OR better -------

SYStem.Option WDTSUS OFF

do arch/tricore/flash/tc38x "PREPAREONLY"

flash.reprogram.all
data.set 0xAF00000--0xAF01FFFF %long 0
flash.reprogram.off

flash.reprogram.all
data.load.binary file.bin 0xA0000000--0xAF01FFFF 
flash.reprogram.off

