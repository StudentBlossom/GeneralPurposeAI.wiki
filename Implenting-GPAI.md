Step 1 create an instance of your AI 
1. GPAI ai = new GPAI
2. change all the settings using GPAI.settings
3. then use ai.initializer() 
(look in the comments to see the paramaters)
step 2 make an int decision = ML.decision to figure get an action
simply use a statement or an array of functions to get do the action.
you can have 1 AI work multiple times a tick, parallel but they work from the same dataset (called twinning here)
After making an instance you can change the settings (highly recommended) please use the static .initializer() function.
for any helps or tips please ask on this github page

You have implemented your AI, but how do you really use it? well the int it gives when you make it a decision is 1 to and including n (so if you set it to 3 it will return 1 2 3) IF your AI returns 0 it means that it believes it has no viable options. you either put makesamechoices to false, or donkey to true, or some of the other settings, it can never be 0 on it's own. it is up to you to handle it.

//The reason why you have to initialize is cause 1 some arrays have to be declared with size and 2 some arrays have to be generated with values from settings

=====example======
GPAI ai = NEW GPAI(3,5,1);
GPAI.settings.finetune.reward=50;
ai.initializer();

