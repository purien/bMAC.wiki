Welcome to the bMAC wiki!

The goal of the bijective MAC (bMAC) is to compute an integrity value, which cannot be guessed by malicious software.

In classical keyed MACs, MAC is computing according to a fixed order.

In the bijective MAC, the content of m addresses {A(0)...A(m-1)} is hashed according to a hash function H, and a permutation P(x) (i.e. bijective application with x in the range 0...m-1) so that :

