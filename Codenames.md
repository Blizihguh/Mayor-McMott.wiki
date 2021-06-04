Codenames is a classic word game for 4+ players. Players split into two teams, and take one of two roles. Each team has a single Spymaster, who knows all of the team's secret words; the rest of the players see only a grid of 25 words, and have to figure out which of the words belong to them, based on single-word clues given by the Spymaster. Adding a pinch of extra tension is the assassin: one of the 25 words is a deadly assassin, and if either team picks this word, they'll instantly lose!

# Codenames Commands

## !start/!vc
Snytax: <@player_1> <@player_2> ... <@player_n>
* Teams alternate: the first player mentioned will be on the Red team, the second will be on the Green team, the third on the Red, etc.
* The first two players mentioned are the Spymasters; the first player mentioned will be the Red Spymaster, and the second will be the Blue Spymaster.

## !quit
Syntax: !quit
* Ends the game.

## (Non-Spymaster only) !pick 
Syntax: !pick \<word>
* After a clue has been given, pick a word that you think is your color.
* If you are right, the round will continue (unless you're out of guesses); if you're wrong, the round will instantly end, passing play onto the other team.

## (Non-Spymaster only) !pass
Syntax: !pass
* If you still have guesses left, but you don't want to use them, you can pass, ending the round and passing play onto the other team.

## (Spymaster only) (DM only) !status
Syntax: !status
* The bot will send you an updated status message, removing any words that have been flipped over.

## (Spymaster only) (DM only) !clue
Syntax: !clue \<number> \<clue>
* \<number> can be any number from 0-25, or "unlimited". Giving 0 or unlimited will give your team unlimited guesses; 0 means "don't pick a word that has to do with this clue," whereas unlimited means "pick some number of words that have to do with this clue." A number from 1-25 will give your team that number of guesses, plus one.
* \<clue> can be any string, including spaces. (Your clue is supposed to be only one word, but this is flexible, particularly for compound words, proper names, etc. For instance, giving "The United States Postal Service" would probably be fine, even though it's technically five words. At any rate, it's a game and you can choose to make up whatever rules for clues you want. Mayor McMott is a mayor, not a cop!)