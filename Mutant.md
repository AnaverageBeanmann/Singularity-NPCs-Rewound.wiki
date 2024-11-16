![20241115182911_1](https://github.com/user-attachments/assets/1015e2d3-c218-4b81-b5c7-99f237b44c63)
*Image is a placeholder and subject to change*

The Mutant is the first enemy you encounter in Singularity.

Health: 150

Attacks:
- Standing Swipe (15 DMG)
- Bite (10 DMG)
- Sprinting Slash (20 DMG)
- Leap (20 DMG)
- Crawling Slash (10 DMG)

Normally, Mutants will choose between the standing swipes or bite attacks.
Mutants have reduced melee range during the bite attack; this reduced range feature is likely going to be removed or reworked.
While sprinting, they will attack with a sprinting slash.
Mutants cannot leap while sprinting.
After doing a leap attack, Mutants will have to wait between 15 to 50 seconds before they can do another.
The crawling slashes are the only attack Mutants can use while crippled.

If a Mutant is on fire, they will use different movement animations, scream occasionally, and they're more likely to flinch when hit.

Mutants can lay on the floor if you make them a guard.
They will wake up when you get close enough or they take damage.

Mutants can sprint, which is dependent on two values.
These values are their Patience and Impatience meters.
When a Mutant spawns, their patience meter is set to a number between 1 and 500.
A Mutant's impatience meter will increase by 1 point every time they think if the following conditions are met:
- The Mutant has a valid enemy
- The Mutant can see their current enemy
- The Mutant's current enemy is farther than 800 units
- The Mutant's sprint impatience is less than their patience

If a Mutant has no valid enemy, their impatience will drain by 1 point when they think.

Mutants can start sprinting when the valid conditions are met:
- The Mutant's sprint impatience is greater than or equal to their patience
- The Mutant is not currently sprinting
- The Mutant is not on fire

Mutants will stop sprinting after attacking, being set on fire, or if they don't have a target while sprinting.
When a Mutant stops sprinting, their patience meter will be changed to a different number between 1 and 500.

Mutants will sometimes back off from their current enemy if the following criteria are met:
- Their "retreat time" timer has run out
- Their current enemy is within 300 units
- They can see their current enemy
- The Mutant is not already busy with another action
- The Mutant isn't sprinting
- The Mutant isn't on fire

After backing off, the retreat timer is set to a number between 10 and 45.

Mutants can try to dodge enemy melee attacks if the following criteria are met:
- The Mutant is within 75 units
- The Mutant isn't busy with another activity
- The Mutant's dodge timer has run out
- The current enemy is doing a melee attack
- The Mutant isn't on fire

When the Mutant dodges, it will have to wait between 2 to 7 seconds before it can dodge again.
This feature does not work with players, only npcs.

When a Mutant retreats, dodges, or flinches, they might start walking at their target.
For it to start walking, their current enemy has to be within 150 units.
If the Mutant is walking and their target gets farther than 500 units, or they don't have a target, they will start running again.

Mutants have hitgroup-based flinching, and can also be crippled by shooting their legs.
Crippled Mutants cannot sprint, retreat, dodge, or use the burning movement animations (although they will move slower and still scream when on fire).
Mutants can naturally spawned crippled via a pair of ConVars for it.
Mutants that spawn crippled spawn with only half of their max health.
The default chance is a 1/5 chance, or in other words, a 20% chance.
This chance can be modified to your liking, or if you prefer, you could disable crippled Mutant spawning naturally entirely.
![20241115182847_1](https://github.com/user-attachments/assets/991a8f61-fd71-40a2-8995-4b8175636bd8)
*A crippled Mutant*