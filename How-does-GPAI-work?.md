# EXPLAINING CONCEPTS


## Stuff to know beforehand:
* Every unique combination of bits is a unique number.
* A dictionary is used to store values associated with a number.


### HOW DOES IT WORK (ultra-basic)
The AI has a memory that consists of the inputs/enviroment and what options are good in what environment and which options are bad. You give it the full environment(the inputs) and it goes through different ways of looking at the environment and thinks back into it's memory to see which option (output) is a good/bad idea, then at the end it gives you what it options it thinks you should do!

### HOW DOES IT WORK(basic)
The input you give exists out of (max) 8 bytes. But the AI does not know which of the bytes are important or how to combine them. so what it does is it checks every combination. of the inputs. let's give the bytes letters, so abcedfgh. the AI thinks back to the times were A=8 then it thinks back to the time were B =2 then it thinks back to every time where A=8 and B=2 at the same time. it does this for every combination of all the letters and values those letters have. When it thinks of a memory it gets the score of each option it has. so if it has 3 options it will think of those 3 options. 