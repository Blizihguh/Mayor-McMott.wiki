Letter Jam is a cooperative word game for 2-6 players (although Mayor McMott can go all the way up to 9, just 'cuz). [It's much easier to understand when explained visually](https://www.youtube.com/watch?v=BwI-ZdQQZdc). The general idea is that everybody has a set of letters in front of them, which can be unscrambled to spell a word. You never look at your own letters! But players can give clues that will help you figure out what your letters are, and at the end of the game, you'll have a chance to unscramble your word. If everybody spells a word successfully, you all win!

# Letter Jam Commands

## !start/!vc
Syntax: !start letterjam \<optional: auto>
* If you do NOT give the optional argument "auto", then at the start of the game, each player will pick a word for another player to unscramble. With the auto option, the words will be chosen at random by Mayor McMott.

## !quit
Syntax: !quit
* Exits the game.

# Start of Game
If the "auto" argument was not given when starting the game, pick a word for another player using !pick.

## (DM only) !pick
Syntax: !pick \<word>
* Pick a word to give to another player. The word cannot contain the letters J, Q, V, X, or Z.

# Giving a Clue
To give a clue, the !pick command is also used. You can preview what your clue will look like to other players with the !preview command.

## (DM only) !pick
Syntax: !pick \<word>
* Pick the word to give as a clue.
* The format for this is a little counter-intuitive (out of necessity), but you can preview the word before you give it using the !preview command.
* To use a letter from one of the players or stands, use the corresponding number. For instance, if Player 1 is Alice, and you want to use Alice's letter, you would type a 1 instead of her letter. To use a bonus letter, just type the letter as normal. Finally, to use a wildcard, type an asterisk.
* For instance, suppose you're playing a game with Alice (Player 1) and Batman (Player 2). Alice's current letter is R, and Batman's letter is O. The stands (representing players 4, 5, and 6) hold the letters K, C, and L. Finally, your team has acquired a bonus letter, E. If you wanted to give the word "ROOKIE" as a clue, you could do this with the command `!pick 1224*E`. This would display to Alice as "-OOK*E", and to Batman as "R--K*E". 
* Alternatively, you could give the word "LOCKER", which you would pick with the command `!pick 6254E1`. You could also use the wildcard instead of using your bonus letter, with the command `!pick 6254*1`.

## (DM only) !preview
Syntax: !preview \<word>
* The format for !preview is exactly the same as !pick, above. However, instead of actually picking the word, Mayor McMott will instead present you with the chosen word, as it would display to every other player. You can use this to visualize how helpful your word would be for other players, or to make sure you entered it correctly.

# Responding to a Clue
When someone else has given a clue that uses your letter, you must either flip or choose not to flip, using the corresponding commands.

## (DM only) !flip
Syntax: !flip \<letter>
* If you feel you know what your letter is, you can flip, moving onto your next letter. If your current letter is a bonus letter, you must also supply a guess as to what your letter is; if your guess is correct, you'll receive the bonus letter to use later.

## (DM only) !noflip
Syntax: !noflip
* Alternatively, if you're not sure what your letter is, you can choose not to flip.

# End of Game
At the end of the game, you must use the !flip command to try to spell a word.

## !flip
Syntax: !flip \<guess>
* At the end of the game, you must flip your cards over in an attempt to spell a word. The syntax for your guess is similar to the syntax for giving a clue: the 1st letter you had is represented by the number 1, the second by the number 2, etc. If you want to use a bonus letter, just type the appropriate letter; if you want to use a wildcard, just use an asterisk.
* For example, if you think your first letter was a C, your second was an E, your third was an H, your fourth was an M, and your fifth was an R, you could use the command !flip 42513 to hopefully spell the word "MERCH".
* Alternatively, say you're not sure about your fifth letter. If you have the bonus letters I and T, and nobody has used the wildcard yet, you could use the command !flip 1324I*T to try and spell "CHEMIST".