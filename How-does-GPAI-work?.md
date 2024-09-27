# EXPLAINING CONCEPTS


## Stuff to know beforehand:
* Every unique combination of bits is a unique number.
* A dictionary is used to store values associated with a number.
* an input is/can never be 0

# DETAILED EXPLENATION IN NON TECHNICAL TERMS

### HOW DOES IT WORK (ultra-basic)
The AI has a memory that consists of the inputs/enviroment and what options are good in what environment and which options are bad. You give it the full environment(the inputs) and it goes through different ways of looking at the environment and thinks back into it's memory to see which option (output) is a good/bad idea, then at the end it gives you what it options it thinks you should do!

### HOW DOES IT WORK(basic)
The input you give exists out of (max) 8 bytes. But the AI does not know which of the bytes are important or how to combine them. so what it does is it checks every combination. of the inputs. let's give the bytes letters, so abcedfgh. the AI thinks back to the times were A=8 then it thinks back to the time were B =2 then it thinks back to every time where A=8 and B=2 at the same time. it does this for every combination of all the letters and values those letters have. When it thinks of a memory it gets the score of each option it has. so if it has 3 options it will think of those 3 options. and it gives you a random one based on the size of the option, the bigger the more likely.

### HOW DOES IT REMEMBER THE ENVIRONMENT/INPUT STATIC (medium)
So let's say we have 3 inputs, the inputs can be 1-99 and for this instance we say they are (x)31, (y)5, (z)87. And as stated before they are combined in every way (x,y,z,xy,xz,yx,xyz). It is a simple elegant solution. We start very simple by putting the numbers in a row: 31, 5, 87 (we make the 5 to an 05) becomes 310587. this numbers stands for when x=31 y=5 z=87! Now the number 310587 not only saves what each input is, it also stands for xyz. The AI has to make a number that stand for xz, so when x=31 and z=87. It has to do so while remembering that the numbers stand for x and z and not for y. Instead of making it 310587 it makes it 310087, so that number stands for when x=31 and y=87, just remembering y is 000500. 

### HOW DOES IT REMEMBER THE ENVIRONMENT/INPUT STATIC (hard)
So instead of in decimal code it remembers everything in bytes but the principal is the same, however the max is 8 inputs, and if we need to make a unique combination of all we need (2^8)-1 combinations which is exactly enough for 1 byte. So a simple for loop on a byte is simple, we then use bitmasking to set the needed bytes to 0. read the bytemask function to understand it better