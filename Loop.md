# Heartbeat
The loop, also game-loop, is the heart of applications that rely on frequent rendering of scenes to create moving visuals. That is not the case for all games, but many. The loop dispatches a LOOP_FRAME event with every beat to all registered consumers. The desired framerate is adjustable and can be based on arbitrary time instances. The default setup is tying the framerate to the browsers animation-request functionality and base the timing on Time.game.

# LOOP_MODEs
Explain LOOP-Modes
- FRAME_REQUEST stops when window loses focus
  - coming back a lot of time has passed in last frame
  -> see proposal for frametime-limitation for physics
- Others continue