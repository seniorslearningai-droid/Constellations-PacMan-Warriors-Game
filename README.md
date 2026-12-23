# Thornwood Hunt

A maze-chase arcade game. You play a warrior cat racing through a forest maze. Clear the glowing scent trail, hunt the prey and keep away from the foxes.

## How to play

1. **Choose your warrior.** Each of the six cats has its own skill:
   - **Jadewind** (tortoiseshell) makes prey easier to catch. It notices you later, runs slower and tires sooner, and you can pounce from a little farther away.
   - **Tinykit** (black tabby with copper stripes) is tiny, so the foxes have to get closer to catch you.
   - **Goldpelt** (bright gold with a white shoulder stripe) gets double points for prey and for iced foxes.
   - **Nightbreeze** (jet black with big yellow eyes) has speed powers and runs much faster than the others.
   - **Silversplash** (silvery gray with white ears) keeps the foxes iced longer after catmint.
   - **Echosong** (light gray and fluffy, with green eyes) sings the foxes into moving a bit slower.
2. **Choose your prey.** The **squirrel** stops to nibble and is easier to stalk. The **rabbit** never stops hopping, but it's worth more points.
3. **Clear the scent trail.** Eat every glowing mark to finish the level. The prey breaks cover twice a level. Catch it before it escapes, or before a fox scares it off.
4. **Watch out for the four foxes.**
   - **Ember** chases you directly.
   - **Sleet** tries to cut you off.
   - **Ash** flanks you.
   - **Rook** goes after your prey.
5. **Eat catmint** (in the corners) to make the foxes flee. Catch them while they're blue to chase them back to their den for bonus points.

There are three levels: Thornwood (summer), Ember Hollow (autumn) and Frostfall Ridge (winter). After Frostfall Ridge they repeat and get faster.

## Playing together

The title screen has three ways to play:

- **Play** is a hunt for one player.
- **2 players** is for two players on one keyboard. Each player picks a warrior. Player 1 moves with **WASD** and Player 2 with the **arrow keys**. You share the scent trail and the foxes, but each player keeps their own score and lives. The hunt ends when both cats are out of lives.
- **Online** is for two players on different computers. Type your name, and other players online will see it with your warrior. Press **Invite** next to someone, and they can press **Join** or **No thanks**. The player who sends the invite chooses the prey.

Playing online needs the game website, which has the internet connection the game uses: https://seniorslearningai-droid.github.io/Constellations-PacMan-Warriors-Game/

## Controls

| Action | Keys |
| --- | --- |
| Move | Arrow keys or WASD |
| Move, 2 players | Player 1: WASD. Player 2: arrow keys |
| Pause | P or Esc |
| Sound on/off | M |
| Full screen | F, or the full-screen button at the top |
| Phone or tablet | Swipe on the board, or use the on-screen arrows |

## Running it

The whole game is one file, `index.html`, with no build step. Open it in a web browser to play.

Online play uses the Firebase Realtime Database in the `warrior-cats-pacman` Firebase project. Everything is kept under `thornwood/`: who is online (`lobby`), invitations (`invites`) and the hunts in progress (`rooms`). The player who sends the invite runs the game and sends it to the other player about 15 times a second. The other player sends back only the direction they want to go. Nothing is kept after a hunt ends. The database rules are in `database.rules.json`. Copy them into the Rules tab of the Realtime Database in the Firebase console.
