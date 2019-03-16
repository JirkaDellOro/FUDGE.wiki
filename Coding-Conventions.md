# Self-explanatory
The developers code must be self-explanatory. This requires the strict use of naming conventions. Use names, that clearly explain the activity or information addressed and don't be greedy with letters. Short names are allowed only in very small scopes or when their meaning is clear by convention, such as y for a vertical position.
# Explicit typing and semicolons
Strictly use explicit typing whereever possible. The type "any" is prohibited. Always end statements with semicolon.
# camelCase for names of variables and functions, functions describe activities
The names of variables and funktions must start lowercase and may have uppercase letters following indicating the start of a new part in a compound name such as "animalLion". Names of functions and methods strictly describe activities e.g. calculateHorizontalPosition(...) or questions e.g. isHit()

- 4. Names of formal parameters start with underscore
Die Namen formaler Parameter in Funktionen beginnen mit einem Unterstrich.
- 5. PascalCase for classes, interfaces and namespaces/modules
Die Namen von Klassen, Interfaces und Modulen beginnen mit einem Großbuchstaben und folgen ebenfalls der Kamelnotation. (PascalCase)

- 6. All capital letters for enums, support readability using underscores
Die Namen von Enumerations und deren Elemente werden durchgehend mit roßbuchstaben geschrieben. Wortteile werden bei Bedarf mit Unterstrich getrennt.

- 7. Use double quotes for literal strings
Literale Zeichenketten werden in doppelte Anführungszeichen geschrieben.
- 8. Use comments for separation and to support clarity. Use JSDoc-Format for reuse in other programs
Kommentare werden eingesetzt, um Programmteile abzugrenzen und die Verständlichkeit zu erhöhen. Programmteile, die von anderen Skripts genutzt werden sollen, werden im JSDoc-Format kommentiert 
(/** … */)