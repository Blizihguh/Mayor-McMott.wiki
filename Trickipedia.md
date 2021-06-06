Trickipedia (better known by the infinitely worse name "Two of These People Are Lying") is a social deduction trivia game invented by [Tom Scott and the Technical Difficulties](https://www.youtube.com/watch?v=jq_Kh2rV3x8). Every round, one player is the judge, and the other players (traditionally three other people, but the game plays well with other numbers) each select an interesting Wikipedia article, news story, or other piece of trivia that they think the Judge will not have heard of. Each player submits the title of their article, and Mayor McMott chooses one of the submitted articles to reveal at random. After giving everybody a few minutes to think, the judge asks everybody what the article is about -- and then has to determine which answer is the truth, and which are a total fabrication!

## Trickipedia Commands

## !start/!vc
Syntax: !start Trickipedia <@player_1> <@player_2> ... <@player_n>
* Whoever sends the start command will be the judge. The judge does not need to mention themselves in the command, but it's okay if they do (which also means the game works fine with !vc).

## !reveal
Syntax: !reveal
* When everybody has submitted an article, use the command !reveal in the game channel to have Mayor McMott pick an article.

## (DM only) !pick
Syntax: !pick \<article title>
* Players other than the judge use the !pick command to choose an article. The article title can be anything, including spaces.
* Make sure to type the name of the article, NOT the link to the article! Also, make sure to do the !pick command in DMs with the bot -- don't post the title of your article in the game channel!

## !quit
Syntax: !quit
* Ends the game without revealing an article.