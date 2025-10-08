# Repeat
A repeat loop not intended to be used with iterator, its iterator variable will always be %%A and cannot be changed.

## Basic Syntaxis
```kova
repeat <init> <limit> -> {
	
}
```
## Arguments
| Argument | Definition | 
| -------- | ---------- |
| Init | Init of the range iterator |
| Limit | Limit that the iterator must reach |
## Example of use
```kova
define main -> {
	repeat 0 10 -> {
		print "This is a loop"
	}
}
```

# Read iteration
Read a file content and iter over its lines.

## Basic Syntaxis
```kova
read <path> -> <i> <v> {
}
```
## Arguments
| Argument | Definition | 
| -------- | ---------- |
| path | Path of the file that we want to read |
| i | Index variable, will increment on each iteration of the loop |
| v | Value variable, will contain the value of each iteration |

**NOTE: IT IS MANDATORY TO USE %EM%v%EM% OR %EM%i%EM% TO LOAD THE ACTUAL VALUE OF THE VARIABLES WITHIN A LOOP, CHECK THE EXAMPLE BELOW.**

## Example of use
```kova
define main -> {
	read myFile -> line content {
		print "[%EM%line%EM%] %EM%content%EM%"
	}
}
```
# Iteration
Iter over a string/line/array

## Basic Syntaxis
```kova
iterate <src> -> <i> <v> {
}
```
## Arguments
| Argument | Definition | 
| -------- | ---------- |
| src | String that we want to iter over|
| i | Index variable, will increment on each iteration of the loop |
| v | Value variable, will contain the value of each iteration |

**NOTE: IT IS MANDATORY TO USE %EM%v%EM% OR %EM%i%EM% TO LOAD THE ACTUAL VALUE OF THE VARIABLES WITHIN A LOOP, CHECK THE EXAMPLE BELOW.**
**NOTE: IF YOU WANT TO ITER OVER A STRING YOU MUST USE " 'string here' ", THE COMPILER WILL REMOVE THE "" AND WILL ALLOW THE TRANSPILATION TO SUCCESFULLY RUN, ONLY KEEPIN THE '' ON THE FOR STATEMENT.**
**NOTE: WHEN ITERATING OVER A LINE RETREIVED USING READ, YOU DO NOT NEED TO USE THE STRUCTURE MENTIONED ABOVE!**

## Examples of use
```kova
define main -> {
	var str "hola mundo"

	iterate " '%str%' " -> pos word {
		print "%EM%word%EM%"
	}
}

define main -> {
	iterate " 'hola mundo' " -> pos word {
		print "%EM%word%EM%"
	}
}
```


# Pointer loop
Using unsafe labels AKA "codePointers" to make custom and unsafe loops within safe labels.
## Example of use
```kova
define main -> {
	.unsafe
		print "Unsafe loop"
	point unsafe
}
```



# Fast stack addition and subtraction
Just like C++ you can add or substract 1 from a variable typing less.
## Basic Syntaxis
```kova
++ <variable>

-- <variable>
```
## Arguments
| Argument | Definition |
| -------- | ---------- |
| Variable | Name of the variable to modify |
## Example of use
```kova
define main -> {
	var x 20
	// Sum 15 times 1 to x
	repeat 0 15 -> {
		++ x
	}
	print "%x%"
	// Substact 25 times 1 to x
	repeat 0 25 -> {
		-- x
	}
	print "%x%"
}
```

# Break
Direct transpilation of break.
## Example of use
```kova
define main -> {
	read myFile.txt -> line content {
		iterate content -> pos word {
			eval "%em%word%em%" equal "end" -> break
		}
	}
}
```
