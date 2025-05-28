# Print
Print content on screen.
## Basic Syntaxis
```kova
print "<content>"
```
## Arguments
| Argument | Definition |
| -------- | ---------- |
| Content | Content to print, variables can be used with %variablename% or %escEM%variablename%escEm% |
## Example of use
```kova
define main -> {
	print "Hello world"
}
```

# Println
Direct transpilation of echo.
## Basic Syntaxis
```kova
println
```
## Example of use
```kova
define main -> {
	print "Hello world"
	println
	print "Spaced"
}
```

# Clear
Clears the screen buffer, direct transpilation of cls.
## Basic Syntaxis
```kova
clear
```
## Example of use
```kova
define main -> {
	print "This wont be seen"
	clear
	print "This will be seen"
}
```

# Input
Retreives user input.
## Basic Syntaxis
```kova
input <variable> -> "<display>"
```
## Arguments
| Argument | Definition |
| -------- | ---------- |
| Variable | Variable where the obtained input will be stored |
| Display | Text that will be displayed while asking the user for its input |
## Example of use
```kova
define main -> {
	input Age -> "Whats your age" 
}
```

# Title
Changes the window's title.
## Basic Syntaxis
```kova
title <display>
```
## Arguments
| Argument | Definition |
| -------- | ---------- |
| Display | Text that will be displayed on the title's bar of the window. |
## Example of use
```kova
define main -> {
	title "My cool app"
}
```