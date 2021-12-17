# Common
A finite state machine is a structure that helps organize the behavior of entities in a game. A state machine behavior can be observed in many devices of our modern world like vending machines. Actions are performed according to a sequence of events and the current state of the machine. The same event, like pressing the same button, may yield a different behavior if the machine is in a different state than before. Think of clocks where time and alarm can be set only by two commands, the short and long press of a button.

In a game, consider a non-player-character acting as a guard. This guard has a range of action near a gate it observes and a limited set of states it can take on. It reacts to a few events, switches states according to those and performs state-specific actions.

state | action | trigger | transition | next state
--- | --- | --- | --- | --- 
IDLE | stand around snoozing | timeout | pickup weapon and extend range of perception | PATROL
| |  | see or hear something closeby | prepare weapon and increase speed | CHASE 
PATROL
CHASE 

# FUDGE State Machine
The fundamental aspects of the state machine structure implemented in FUDGE are states, actions, transitions, instructions and the state machine itself. 