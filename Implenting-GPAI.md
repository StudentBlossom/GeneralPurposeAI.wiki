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

//The reason why you have to initialize is cause 1 some arrays have to be declared with size and 2 some arrays have to be generated with values from settings

=====example======
GPAI ai = NEW GPAI(3,5,1);
GPAI.settings.finetune.reward=50;
ai.initializer();

