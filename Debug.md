# DebugTargets
A common tool for observing the internal function of a web application is to print information to the console. This functionality can be helpful with other targets than the console like the alert box, a textarea on the screen or sending the information over the network to another device or store it in a file. FUDGE implements a Debug-class that can route information to these targets. Subclasses of DebugTarget serve the different targets, implemented are at this time DebugConsole, DebugAlert, DebugTextArea. Other target may be implemented in the future.

# Setup
Instead of using `console.log(...)`, `console.error(...)` etc., use `Debug.log(...)`, `Debug.error(...)`. In the standard use case, this routes output to the console. To activate other targets, set filters on the target for the output methods. So a filter for `error` on DebugAlert, will additionally open the alert box and display the message there, when `Debug.error(...)` gets called.
 

