#php #testing

Tags: [[Backend]]

- PHPStan is a static code analyzer that finds bugs
- Pick a level and run the tool to find any errors
- Generate a baseline to ignore existing errors
- Run it locally and/or as part of the CI/CD process


## Installation:
---

```
php composer require --dev phpstan/phpstan
```

## Running PHPStan
---

```
./vendor/bin/phpstan analyze -l# directory1 dictory2 directory...
// with # being any number, ranging from 0 to 9
```


### Levels
---

|level|description|
|---|---|
|0 | idk |
|1 | idk |
|2 | idk |
|3 | idk |
|4 | idk |
|5 | idk |
|6 | idk |
|7 | idk |
|8 | idk |
|9 | idk |

## Fixing errors:
---

Usually there will be a ton of errors detected even when the project is working upon initialization. What you can do is set-up a baseline that ignores the initial set of errors.

This can be done by following this command:

```
./vendor/bin/phpstan analyze -l# directory1 dictory2 directory... --generate-baseline
```

then run PHPStan with the baseline file included by appending `-c phpstan-baseline.neon` to the command.

