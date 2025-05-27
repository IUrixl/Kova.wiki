# Define
Definition of a label, it can be used as a function or a label.
## Basic syntaxis
```kova
define <name> -> {
 <- <argument chain>
}
```
## Arguments
| Keyword | Definition |
| ------- | ---------- |
| Name | Name of the label to create |
| <- | Must be inside the brackets, mandatory to retreive arguments from a run |
| Argument Chain | Name of the variables retrieved from the run |
## Example of use
```kova
define sum -> {
	<- num1 num2

	var# result num1 + num2
}
```

# Jump
## Basic syntaxis
```kova
jump <label>
```
## Arguments
| Keyword | Definition |
| ------- | ---------- |
| Label | Name of the label to jump|


# Run
## Basic syntaxis
```kova
run <label> -> <argument chain>
```
## Arguments
| Keyword | Definition |
| ------- | ---------- |
| Label | Name of the label to call |
| -> | Derivation sign, only mandatory when passing arguments |
| Argument Chain | Bunch of arguments, can be variables or quoteds and need to be spaced |

## Example of use
```
kova
define main -> {
	run showOnScreen -> "Hello world"
	run showHiOnScreen
}

define showOnScreen -> {
	<- str

	print "%str%"
}

define showHiOnScreen -> {
	print "Hi"
}
```