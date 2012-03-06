Consistent coding style makes code easier to maintain.  When submitting pull requests containing new code or modifications to existing code, please try to stick to these guidelines.  If ever in doubt about anything here or in the code, simply ask about it on the forums or IRC.

## Indentation
* Indent blocks with **8**-character **tabs**, never spaces.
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
* Standard Java conventions apply for other areas like letter-casing.