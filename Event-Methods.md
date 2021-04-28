# Original Method

The original flower dance method, `setUpMainFestival()` is called after the Lewis's dialogue finishes. It can roughly broken up into four components:

* Dancer-selection pools set-up
* Insertion of farmers into dance line-up
* Pairing off of remaining NPCs
* Substitution of the names of the dancer pairs into event data notation

The original method prevents selection of custom NPCs, and may incorrectly select modded vanilla NPCs, because the dancer selection pools are hard coded. Rather than selecting eligible NPCs from the current list of NPCs in-game, the method draws on two strongly-typed lists:

* `leftoverMales = {"Sebastian", "Sam", "Elliot", "Harvey", "Alex", "Shane"}`
* `leftoverFemales = {"Abigail", "Penny", "Leah", "Maru", "Haley", "Emily"}`

There is no way to add NPCs to these lists, and any vanilla NPC with an altered gender value will still be placed in their original "leftoverGender" list.

After the leftoverGender lists are created, the game creates a list of all farmers in the session, removes disconnecting farmers, and then checks to see which farmers have a dance partner (and therefore are participating in the dance).

# FDF Method