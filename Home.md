# Horse Racing/Betting Game JS
The task that is given in this BSc first year - second semester assignment, is to build the logic of a web based horse race/betting game with JavaScript.
<br><br>
## Design

***

The game is designed to be as pseudorandom as possible.  There are many factors that affect the outcome of the race and the unpredictability of it. 
<br><br>
Horses start at  random speed. They turn on different coordinates according always to the designated turns, and their speed might get a boost. 
<br><br>
Every time a horse takes a turn, a percentage is used to decide whether this horse will increase its speed or not. If it does get a speed boost, this percentage is reduced, if not it stays intact.  
<br><br>
For each horse there are odds generated based on how often the horse can get a boost. The chance for a horse to win is measured with its ability to speed up and overtake the other horses on every turn. 

## Development

***

OOP architecture, three objects were used: Input, Horse and Output.
<br>
Input handles initialization, Horse handles anything relating to the control of the horse and Output handles update and display of results.
<br><br>
## Horse Movement
Knowing 0,0 are the top left coordinates of the window, by `window.innerWidth `, `window.innerHeight` and with a bit trial-and-error, the size of the track is known, `offsetLeft `and `offsetTop `are used to get the position of each horse.
<br><br>
**Speed**: 10-18 (random range at the begining of the race)
**Direction**: RIGHT, LEFT, UP, DOWN (defined as string, Changing CSS class depending on direction)
<br><br>
## Boost and Tiredness
**Boost chance**: 10 -50 (random range defined at horse object creation) <br>


