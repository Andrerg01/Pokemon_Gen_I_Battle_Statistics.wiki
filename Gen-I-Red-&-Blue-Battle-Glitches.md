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

### 003 - Counter Invalid Strike-back ❗️

Counter may strike back damage from an attack that isn't Normal- or Fighting-type, as it normally does. 
For this to happen, the Counter target must have not selected any move the turn Counter was used (for example, due to being frozen, asleep, or switching out), and must have moved first and used a Normal- or Fighting-type damaging move the previous turn. In addition, Counter may also strike back damage from one's own attack. This occurs if the Counter target previously used a Normal- or Fighting-type damaging move before the Counter user successfully used any damaging move during the same turn. If, in the next turn when Counter is used, the Counter target doesn't select a move, the Counter user's own damage will be dealt.

**Valid Versions**: Rd, Gn, Bl, Yl.

### 004 - Critical Hit Ratio Error ❗️

Focus Energy and Dire Hits are intended to quadruple the critical hit rate, but due to a glitch, they will quarter the chance of scoring a critical hit.

**Valid Versions**: Rd, Gn, Bl, Yl.

