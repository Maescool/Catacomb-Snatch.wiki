Consistent coding style makes code easier to maintain.  When submitting pull requests containing new code or modifications to existing code, please try to stick to these guidelines.  If ever in doubt about anything here or in the code, simply ask about it on the forums or IRC.

## Indentation
* Indent blocks with **4**-character-wide **tabs**.  Do not use spaces.
* Use the **[[1TBS|https://en.wikipedia.org/wiki/Indentation_style#Variant:_1TBS]]** style.  Statements such as `if`, `else`, or `while` should include their opening brace on the same line.  Always use braces, even for single-line conditional statements.

### Good
```java
if (condition) {		// Opening brace on same line as statement
	doSomething();
} else {			// else on same line as closing brace
	doSomethingElse();
}				// Final closing brace on a line by itself
```

### Bad
```java
if (condition)
{
	doSomething();
}
```

### Worse
```java
if (condition)
	doSomething();
```
## Splitting Long Lines

TODO

## Spacing

TODO

## Naming
* Stick to **US English** spellings, e.g. use `color` rather than `colour`, `couleur`, or `カラー`.
* Use the standard [[Java naming conventions|http://www.oracle.com/technetwork/java/javase/documentation/codeconventions-135099.html]].
    * Classes and Interfaces should be **nouns** in capitalized **CamelCase**, e.g. `MojamComponent`, `TitleMenu`
    * Methods should be **verbs** in **camelCase** with the first letter lowercase, e.g. `run`, `scaleBitmap`
    * Variables should also be in **camelCase** with the first letter lowercase, e.g. `color`, `blitWidth`
    * Constants should be in **UPPERCASE**, with words separated by underscores ('_'), e.g. `SCALE`, `GAME_VERSION`
* Try to avoid excessively shortening variable names.  Don't use single letters except when their meaning is clear, e.g. `i` as an index in a `for` loop.  Also common are `x`, `y`, `w`, and `h`, but use longer names when appropriate, e.g. `xOffset` instead of `xx`, `x2`, or other equally obscure transformations.