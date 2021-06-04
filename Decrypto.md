Decrypto is a tricksy word game which sees 4+ players trying to straddle the line between genius and madness. Players split into two teams, each of which has four secret words shared among team members. For instance, the Blue team might have the words "Dog," "Figure," "Book," and "Vanadium." Every member of the Blue team can see these words, whereas the Red team cannot; they have their own set of words. Each round, one player on each team tries to come up with a set of clues corresponding to some of their secret words, with the goal that their teammates can deduce which word goes with which clue -- while the _other_ team tries to figure out the same thing, without being able to see the words!

# Decrypto Commands

## !start/!vc
Syntax: !start Decrypto <@player_1> <@player_2> ... <@player_n>
* Teams alternate: the first player mentioned will be on the Red team, the second will be on the Blue team, the third on the Red, etc.

## !quit
Syntax: !quit
* Ends the game.

## (DM only) !gimme
Syntax: !gimme
* If nobody on your team has called !gimme yet, use this command to give clues this round.

## (DM only) !clue
Syntax: !clue \<clue a>; \<clue b>; \<clue c> OR !clue \<clue_a> \<clue_b> \<clue_c>
* After calling !gimme, use this command to give clues.
* If you use semicolons between clues, your clues can include spaces. Alternatively, you can use spaces to separate clues; if you do this, your clues cannot contain spaces (so use underscores, camel case, etc for multi-word clues).

## (DM only) !guess
Syntax: !guess \<numbers>
* Guess the numbers that correspond to these clues.
* For example, if you think the first clue goes to word 2, the second clue goes to word 3, and the third clue goes to word 1, you would do !guess 231.