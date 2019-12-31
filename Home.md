Welcome to the bMAC wiki!

bMAC.ino ([https://github.com/purien/bMAC/blob/master/bMAC.ino](https://github.com/purien/bMAC/blob/master/bMAC.ino)) is a test program, written for Arduino Nano (ATmega328), which implements the _bijective MAC Time Stamped_ (bMAC_TS) algorithm.

The goal of the _bijective MAC Time Stamped_ bMAC (bMAC_TS) is to compute an integrity value, which cannot be guessed by malicious software.

In classical keyed MACs, MAC is computing according to a fixed order.

In the bijective MAC, the content of m addresses {A(0)...A(m-1)} is hashed according to a hash function H, and a permutation P(x) (i.e. bijective application with x in the range 0...m-1) so that :
### 
![bMAC](https://github.com/purien/bMAC/blob/master/image009.png)

For time stamped bMAC (bMAC_TS), the computing time (cT) is exored with the bMAC :
### bMAC_TS = bMAC exor cT

The [bMAC.ino](https://github.com/purien/bMAC/blob/master/bMAC.ino) demonstration code targets an Arduino nano, including an ATmega328 processor, 16MHz clock, 32KB FLASH (including 2KB bootloader), 2KB SRAM, 1KB EEPROM.

The ATmega328 memory size is therefore m= (32+2+1)KB = 35840 bytes.

[bMAC.ino](https://github.com/purien/bMAC/blob/master/bMAC.ino) works with a safe  prime p=35879 (p>m), p=2q+1 (q=17939), with p=7 mod 8

P permutations are defined as:
### 
![Permutation](https://github.com/purien/bMAC/blob/master/image002.png)

###
![Permutation](https://github.com/purien/bMAC/blob/master/image002.gif)

s1 is in the range 1...p-1

gk (generator in Z/pZ) is computed as:

### 
![Generator](https://github.com/purien/bMAC/blob/master/image004.gif)

The parameters {g2,s1,g1} required by a permuation P, are computed from a pseudo random number generator, using a 32 bits seed.

The hash function (H) is Keccak-256.

The figure below shows the distribution of the bMAC computing time for a set of 1418 pseudo random permutations.

### 
![Computing Time Distribution](https://github.com/purien/bMAC/blob/master/bmac_dist.jpg)

For 3 standard deviations (3x3105), the computing time entropy is about 10 bits.

bMAC.ino generates bMAC calculations for random permutations P. 
A screen copy is displayed below.

###
![bMAC at run time](https://github.com/purien/bMAC/blob/master/bMAC_run.jpg)



