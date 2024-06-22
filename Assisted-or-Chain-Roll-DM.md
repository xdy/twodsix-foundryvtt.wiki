With version 5.2 of Twodsix, the DM for assisted / chain rolls is now configurable in settings under
Advanced Ruleset settings -> Rolls - Assisted/Chain Roll DM

The format This configuration string is formated as comma separated integers.  The sequence of DM is ordered based on effect values:  <=-6, -5 to -2, -1, 0 , 1 to 5, >=6.  So for Cepheus Engine, the configuration string would be '-2, -1, -1, 1, 1, 2'. Thus with an effect of 0, the DM would be +1. For all the currently configured rulesets, a default value has been given.

Note that if there are not six integers entered, the chain bonus is always be zero.  If this setting is set to an empty string, the system will set the bonus based on the default setting for the current ruleset _the next time the game is reloaded_.