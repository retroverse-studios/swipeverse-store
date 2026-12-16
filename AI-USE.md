# How AI was used to make the SwipeVerse store

Some people would rather not play games made with AI. This page is here so they can decide with the facts in front of them. The game has [its own page](https://github.com/retroverse-studios/swipeverse/blob/main/AI-USE.md).

## What generative AI models did

- Wrote the decks and realities in the catalog so far: the cards, the answers, what each answer does, and the opening text.
- Made the pictures in the art sets, from written prompts.
- Wrote most of the code: the store pages and the scripts that check the catalog and take in new art.
- Adjusted decks that the deck tester found unfair, by changing what answers do and where they lead.
- Drafted the creator guide, the README and the rules for contributors.

Several different models were used over the life of the project.

## What I did

I chose the worlds, the stories and the subjects of the education decks, and directed the work. I picked the art from the candidates. I reviewed, edited and approved what is published. I make things with AI; I am not an expert game designer.

## What AI did not make

The idea of deciding a ruler's fate one swipe at a time, with four measures to keep off both ends, comes from [*Reigns*](https://www.devolverdigital.com/games/reigns), by Nerial.

Decks sent in by other people belong to them. How they made a deck is theirs to say, if they wish; the store does not ask for it or judge it.

## How the work is checked

- I check decks by playing them. Decks that the tester found unfair are being fixed one at a time, and I play each one before its new version goes live. I do not review the code line by line; the automated checks below do that job.
- The [deck tester](https://github.com/retroverse-studios/swipeverse/blob/main/quality/README.md) checks that every deck can be won and lost, and is not far too easy or too harsh. [`quality/known.json`](quality/known.json) lists the released decks that do not pass yet.
- A script checks every catalog entry for its structure and the content rules. Both run on every change.

Mistakes may remain. If you find one, please [open an issue](https://github.com/retroverse-studios/swipeverse-store/issues) or send a pull request.

## The project history

Most commits carry a co-author line that names the model which helped. A few do not. Treat the whole store as made with AI help.
