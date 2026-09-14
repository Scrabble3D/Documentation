# Word Check Mode
![Main page](../assets/config_wordcheckmode.png)

During the game it might happen that unknown words are placed. Scrabble3D offers three alternatives to check words beginning with a simple game for training purpose up to tournament rules. In any case the validation is done first by the computer based on the dictionary; unknown words are not necessarily invalid. It might be unknown for the computer because it's a very long word and therefore not in the dictionary, for example. And therefore the word can be confirmed anyway after the first check. 

## Takeback
If you activate the option Takeback, the current player is informed in case of unknown words. She decides to place another word or to continue with the poll.

## Poll
First it is checked if the dictionaries of all connected players contain the placed word as well as every connected words (in local games it's of course just one dictionary). In case a word is not found in one dictionary, the move is going to be confirmed in a poll. That means all players decide about the validity. If all players confirm the placed words it is treated as valid, but if only one disagrees the move is rejected.

## Challenge
The move needs to be challenged manually by one player to start the verification, which runs as a poll then. You cannot change your move. This poll makes a lot more sense in network games.

The validation is not done automatically in tournaments. You rather have a certain period (usually a few seconds) to object the move and to start the validation procedure. In Scrabble3D this is done by clicking the toolbar button "Object Placed Word" (you can use also the menu). The procedure then runs as poll- first the check is done silently and only if a word is unknown the confirmation poll is started.

### Options
The options allow fine-tuning the challenge in terms of 

* "Period" how much time the other players have to object a move, 
* "Penalty" how many points are deducted from the player who challenged a valid word, and otherwise 
* "Bonus" what bonus she receives if the word was legimately challenged.

!!! Note

    The computer never challenges a placed word.

## CLABBERS
??? "This option has not yet been implemented in version 4"
  
    CLABBERS, an anagram of SCRABBLE, allows to play words with scrambled letters. The validity check tests not only the word itself but as well any permutation of letters. In real games the player has to specify which word is constituted by the anagram - this does not apply here. The increased ability to play parallel to pre-existing words makes for much higher scores.
