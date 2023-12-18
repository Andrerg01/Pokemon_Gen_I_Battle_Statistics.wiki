This page outlines all the known glitches that happen in Battle for Gen I Red and Blue Pokemon Games, and indicated which will be incorporated into the project and which will be ignored.

**Legend**:
 - ✅: Is incorporated.
 - ❗️: Will be incorporated.
 - ❌: Will not be incorporated.

## 001 - Zero Damage ❗️

If the mode is a damaging move, and the damage calculation yields 0 if it hits a Pokémon whose both types resist the move's type, the move will instead miss as if it were ineffective.

**Valid Versions**: Rd, Gn, Bl, Yl

## 002 - Generation I Miss ❗️

Any and all moves are have a 1/256 extra chance to miss above what was intended, including 100% moves. 
In non-Japanese versions, Swift and Bide skip accuracy checks and always hit, regardless of this bug.

In Pokémon Stadium, the randomly generated integer is between 0 and 254 (inclusive). This prevents moves with 100% accuracy from missing, but also slightly increases the probability of lower accuracy moves of hitting.

**Valid Versions**: Rd, Gn, Bl, Yl. In Pokémon Stadium, the randomly generated integer is between 0 and 254 (inclusive). This prevents moves with 100% accuracy from missing, but also slightly increases the probability of lower accuracy moves of hitting.

## 003 - Counter Invalid Strike-back ❗️

Counter may strike back damage from an attack that isn't Normal- or Fighting-type, as it normally does. 
For this to happen, the Counter target must have not selected any move the turn Counter was used (for example, due to being frozen, asleep, or switching out), and must have moved first and used a Normal- or Fighting-type damaging move the previous turn. In addition, Counter may also strike back damage from one's own attack. This occurs if the Counter target previously used a Normal- or Fighting-type damaging move before the Counter user successfully used any damaging move during the same turn. If, in the next turn when Counter is used, the Counter target doesn't select a move, the Counter user's own damage will be dealt.

**Valid Versions**: Rd, Gn, Bl, Yl.

## 004 - Critical Hit Ratio Error ❗️

Focus Energy and Dire Hits are intended to quadruple the critical hit rate, but due to a glitch, they will quarter the chance of scoring a critical hit.

**Valid Versions**: Rd, Gn, Bl, Yl.

## 005 - Defrost Move Forcing ❗️

If a frozen Pokémon is defrosted before it would have moved that turn, it uses a move that turn, even though it couldn't select a move that turn due to being frozen. This can also allow a Pokémon to use a move with no PP remaining, causing an underflow.

If a Pokémon is defrosted, in the game of the owner of the defrosted Pokémon, the move used will be the last move the player had the cursor over (A random move for the simulator's sake). Since the player does not get to select a move while frozen, this can be a move of another Pokémon in the party.

PP is deducted from the move the Pokémon uses in other player's game (even in its owner's game), regardless of its current PP. If the move had 0 PP, it underflows to 63 PP and removes the effect of one PP Up.

**Valid Versions**: Rd, Gn, Bl, Yl.

## 006 - Exp. All oversight ❌

If the player has an [Exp. All](https://bulbapedia.bulbagarden.net/wiki/Exp._Share) in their bag and uses two or more Pokémon from their party in battle, then the total amount of experience gained overall will be decreased depending on the number of Pokémon used.

**Valid Versions**: Rd, Gn, Bl, Yl.

## 007 - Experience Underflow ❌

In Generation I and II, level 1 Pokémon in the Medium Slow group were calculated to have -54 experience points. However, the game interpreted this value as 16,777,162 experience points. 
If a level 1 Pokémon with negative experience points completed a battle without gaining enough experience points to reach 0 or higher, the game, attempting to determine its level based on the number of experience points it had, would consider it to be at level 245, but it underflows to level 100.

It is due in-part to this bug that no level 1 Pokémon could be found in the wild without abusing a glitch or hacking the game in Generation I and II.

**Valid Versions**: Rd, Gn, Bl, Yl, Sv, Gd, Ct

## 008 - HP Recovery Move Failure ❗️

If a Pokémon uses a recovery move (Softboiled, Rest, or Recover) and the difference between its current HP and maximum HP is any number that leaves a remainder of 255 when divided by 256, the move will fail the same way it would when the difference is 0.

**Valid Versions**: Rd, Gn, Bl, Yl

## 008 - Hyper Beam + Freeze Permanent Helplessness ❗️

If a Pokémon uses Hyper Beam and then becomes frozen before it's set to recharge at its following turn, the Hyper Beam user will be stuck permanently in a state of waiting to recharge, and cannot switch out or select any moves until it faints, or thaws from a Fire move.

If the Pokémon thaws as a result of an opponent's Haze instead of a Fire move, the Pokémon will remain subject to this glitch, and subsequent use of a Fire move will not have any effect on its status either.

**Valid Versions**: Rd, Gn, Bl, Yl

## 009 - Hyper Beam + Sleep Move ❗️

If a Pokémon uses Hyper Beam and needs to recharge, if it is affected by a sleep-inducing move, any other status it may already have (paralysis, burn, poison, or freeze) will be ignored and sleep will be induced regardless. In addition, the sleep-inducing move will never miss, as it will skip any accuracy checks in a similar way to Swift.

Furthermore, if the Pokémon was badly poisoned (by Toxic), the Toxic counter will not be reset.

**Valid Versions**: Rd, Gn, Bl, Yl

## 010 - Invulnerability ❗️

If a Pokémon is fully paralyzed or hurts itself in confusion while in the semi-invulnerable stage of Fly or Dig, all moves (with the exception of Swift, Transform and *possibly* the unleashed damage from Bide) from the opponent will miss or fail until the user switches Pokémon, finishes the battle or successfully performs a charging move (specifically, Fly, Dig, Razor Wind, Skull Bash, and Solar Beam). The user's Pokémon can attack normally during this glitch.

**Valid Versions**: Rd, Gn, Bl, Yl

## 011 - Jump Kick and Hi Jump Kick's Crash Damage ❗️

In Generation I, the deal moves Jump Kick and Hi Jump Kick deal exactly 1HP of crash damage.

**Valid Versions**: Rd, Gn, Bl, Yl

## 012 - Level-up Learnset Skipping ❗️

Pokémon cannot learn moves they should learn at a level if they earn enough experience at once to skip that level.

**Valid Versions**: Rd, Gn, Bl, Yl

## 013 - Mimic Level Up ❗️

If a Pokémon that used Mimic levels up in battle and learns a new [move](https://bulbapedia.bulbagarden.net/wiki/Move), Mimic's effect is reverted. The move copied by Mimic is lost, and Mimic will be usable again.

## 014 - Mirror Move ❗️




