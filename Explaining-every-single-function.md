


Addweights
You put the array as it is currently for the sumweights of the options. and you put in the array of weights you want to add.
It grabs the 2 weights (so the same entry in both arrays) and you multiply them (so the first from the sum times the one you are adding)
you do it for all and save it in the sumweights array, you also add the result to a total. then you go through the sumarray and you divide it by the totalresult of the addition
then return the sumarray. 
or in basics 
we have 0.5, 0.25, 0.15 en 0.1 in the first array
then in the second we have 10, 40, 20 en 100 in de second array
then we get
5,10,3,10


Bytemask
We use the inputbyte as if it was a mask. every bit stands for one input value (byte)
So if we have (downscaled all the values) the byte 1010 and 1111 1011 0111 1001
we get as output
1111 0000 0111 0000
The bits represent the bytes in the long and we mask it.

Bytetolong
we get the input bytearray and simply put them all into a long, 8 bytes = 64 bits. a long = 64 bits.

Decision
THis is a very convoluted, complicated function.
Very simple usage, you put in your input array, you get a single number between 1 and (including) n where n is the amount of decisions.
What actually happens:
it uses bytetolong to make a long out of the input, then using a forloop and bytemask it generates every single combination, it also looks up the generated combinations in it's learned data, then getting the weights from that it uses the addweights to create weights for the decision making. Then it generates each comparison n-1 times, once loose and once including he remaining variables.