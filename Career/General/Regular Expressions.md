#regex

| symbol/s            | description                                                                                                                                                                                               |
| ------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| \[]                 | "character class"                                                                                                                                                                                         |
| ^                   | start of the line                                                                                                                                                                                         |
| [$](#^mei)          | end of the line                                                                                                                                                                                           |
| .                   | match any character as long as its not a new line                                                                                                                                                         |
| \*                  | match zero or more repetitions of character/character class/group                                                                                                                                         |
| +                   | match one or more repetitions of character/character class/group                                                                                                                                          |
| \\d                 | match any digit                                                                                                                                                                                           |
| \\D                 | match any non digit                                                                                                                                                                                       |
| \\s                 | match any white space character                                                                                                                                                                           |
| \\S                 | match any non-white space character                                                                                                                                                                       |
| \\w                 | match any word character (includes numbers)                                                                                                                                                               |
| \\W                 | match any non-word character (special characters)                                                                                                                                                         |
| {x}                 | match exactly repetitions of character/character class/groups                                                                                                                                             |
| [{x,y}](#^cn-cg)    | match between and (both inclusive) repetitions of character/character class/group                                                                                                                         |
| [\\b](#^mwb)        | assert position at a word boundary                                                                                                                                                                        |
| (?\|regex)          | branch reset group                                                                                                                                                                                        |
| regex_1(?=regex_2)  | The positive lookahead (?=) asserts regex_1 to be immediately followed by regex_2. The lookahead is excluded from the match.                                                                              |
| regex_1(?!regex_2)  | not immediately followed                                                                                                                                                                                  |
| (?<=regex_2)regex_1 | The positive lookbehind (?<=) asserts regex_1 to be immediately preceded by regex_2. Lookbehind is excluded from the match                                                                                |
| (?<!regex_2)regex_1 | not immediately proceeded                                                                                                                                                                                 |
| [\|](#^am)          | match a single item out of several possible items separated by the vertical bar. When used inside a character class, it will match characters; when used inside a group, it will match entire expressions |

## Examples:

### Matching Ending Items: ^mei
---
A RegEx to match a test string, *S*,under the following conditions:
- *S* should consist of only lowercase and uppercase letters (no numbers or symbols).
- *S* should end in `s`.

```Python
Regex_pattern = r'^[a-zA-Z]*s'
```


### Capturing & Non-Capturing Groups: ^cn-cg
---
a regex which will match *S* with the following condition:
- should have or more consecutive repetitions of 'ok'.

```Python
Regex_Pattern = r'(ok){3,}'
```


### Matching Word Boundaries: ^mwb
---
A regex which will match word starting with vowel (a,e,i,o, u, A, E, I , O or U).  
The matched word can be of any length. The matched word should consist of letters (lowercase and uppercase both) only.  
The matched word must start and end with a word boundary.

```Python
Regex_Pattern = r'\b[AEIOUaeiou][A-Za-z]*\b'
```

### Alternative Matching: ^am
---
a RegEx that matches *S* under the following conditions:
- must start with `Mr.`, `Mrs.`, `Ms.`, `Dr.` or `Er.`.
- The rest of the string must contain only _one or more_ English alphabetic letters (upper and lowercase).
```Python
Regex_Pattern = r'^(Mr\.|Mrs\.|Ms\.|Dr\.|Er\.)[A-Za-z]+$'
```
