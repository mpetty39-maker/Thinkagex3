# Thinkage Triplified

A cooperative three-word chain party game for 3 to 6 players. Everyone plays on their own phone. No accounts.

## Run it on your computer

    npm install
    npm start

Open http://localhost:3000 in several browser tabs (or on phones on the same Wi-Fi using your computer's address) to try it. `npm test` plays full simulated games and checks the scoring.

## Put it online with GitHub and Render

1. Create a new GitHub repository and push this folder to it (leave `node_modules` out; `.gitignore` already does).
2. In Render choose **New > Web Service** and connect that repository. (Or choose **New > Blueprint** and Render reads `render.yaml`.)
3. If you set it up by hand use: Runtime **Node**, Build command `npm install`, Start command `npm start`, Instance type **Free**.
4. When the deploy finishes, open the `onrender.com` address on a phone. One player taps **Start a new game** and shares the four-letter code. Everyone else taps **Join game**.

Render's free tier puts the server to sleep after a while without visitors. The first person to open it afterward waits about a minute. Games are kept in memory, so a restart or redeploy ends any game in progress.

## How the game plays

- **Link.** Each player is secretly given one word from a lettered list (14 words for 3 or 4 players, 16 for 5 or 6). That word is always the middle word of their chain. They pick the first and last words and type two link words: word 1 - link 1 - YOUR WORD - link 2 - word 3.
- **Think.** Everyone sees each other player's two link words in the order entered, with blanks: `<blank> Drive <blank> Breakfast <blank>`. Guessers fill the blanks in order, can switch between players, and can leave blanks empty.
- **One clock.** 3:00 (3 players), 3:30 (4), 4:00 (5), 4:30 (6) covering both phases. If time runs out during Link there is no Think phase and the round scores 0. In Think, locked or filled guesses count.
- **Scoring (per guess).** Whole chain right, in order or exactly reversed (A-B-C or C-B-A): +5. Otherwise, if two neighbouring words in the guess are neighbours in the real chain, in either order (A-B or B-A, B-C or C-B, in slots 1-2 or 2-3): +2. Anything else: 0. A star doubles a scoring guess; a starred guess that scores nothing costs 2.
- **No duplicate chains.** Because every player's own word is the middle word, and no two players share a word, two chains can never match (even reversed). The duplicate-vote code is still in the server but cannot trigger.
- **Team result.** The top target is 75% of a truly perfect game (every guesser getting every chain fully right in all 3 rounds, plus 25% for stars): n x (n-1) x 3 x 5 x 1.25 x 0.75, rounded. Bands are percentages of that target: 90%+ Excellent, 80-89 Good, 70-79 OK, 60-69 Satisfactory, 50-59 "Were you really trying?", under 50 "Not good! Better luck next time." Beating the target is still Excellent. Change `PERFECT_FACTOR` in `server.js` to make the target easier or harder.

## Tuning

All numbers are constants at the top of `server.js`: `ROUND_SECONDS`, `WORD_COUNT`, `SCORE_BY_SLOTS`, `STAR_MULTIPLIER`, `STAR_MISS_PENALTY`, `PERFECT_FACTOR`, `MIN_WORDS`. Word lists live in `words.js` (each list needs at least 48 words).

## "See how to play" pictures

Put the tutorial pictures in `public/howto/` (1.png, 2.png, 3.png, 4.png; jpg, jpeg, webp and gif also work, any number of pictures). When the folder has pictures, a "See how to play" button appears on the start screen and in the lobby. It opens the pictures full screen, one at a time, with Back/Next buttons (or swipe). With no pictures the button is hidden. Commit the pictures to GitHub like any other file and Render redeploys with them.
