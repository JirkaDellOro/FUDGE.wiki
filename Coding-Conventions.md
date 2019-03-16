# Self-explanatory
The developers code must be self-explanatory. This requires the strict use of naming conventions. Use names, that clearly explain the activity or information addressed and don't be greedy with letters. Short names are allowed only in very small scopes or when their meaning is clear by convention, such as y for a vertical position.
# Explicity
Strictly use explicit typing wherever possible. The type "any" is prohibited. Always end statements with semicolon.
# Variables and functions
The names of variables and functions must start lowercase and follow the camelCase notation, with uppercase letters indicating the start of a new part in a compound name such as "animalLion". The names of variables describe an information or an object. Names of functions and methods strictly describe activities e.g. calculateHorizontalPosition(...) or questions e.g. isHit()
# Formal parameters
Name formal parameters in a functions signature like variables, but prefix them with an underscore
# Classes, interfaces and namespaces/modules
Names of classes, interfaces and namespaces or modules start with an uppercase Letter and then follow the camelCase notation (PascalCase). The name describes exactly one object of that type, not an activity e.g. ObjectManager. 
# Enums
The names of enumerations and their elements are written all uppercase, with underscores seperating parts of the name e.g. EVENT_TYPES.EXIT_FRAME
# Literal strings
Literal strings should be enclosed in double quotiation marks e.g. "Hello World!"
# Comments
Use comments sparsely! If you feel that some code needs commenting rethink it and the naming.


Use JSDoc-Format for reuse in other programs
Kommentare werden eingesetzt, um Programmteile abzugrenzen und die Verständlichkeit zu erhöhen. Programmteile, die von anderen Skripts genutzt werden sollen, werden im JSDoc-Format kommentiert 
(/** … */)