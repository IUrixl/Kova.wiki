# In
Load file on a variable.
## Basic Syntaxis
```kova
in <variabe> <- <path> 
```
## Arguments
| Argument | Definition | 
| -------- | ---------- |
| Variable | Variable where the file content will be loaded |
| Path | Path of the file that will be loaded |
## Example of use
```kova
define main -> {
	in myVar <- file
}
```

# Out
Write on a file.
## Basic Syntaxis
```kova
	out <path> -> {
	}
```
## Arguments
| Argument | Definition | 
| -------- | ---------- |
| Path | Path of the file that will be written on |
## Example of use
```kova
define main -> {
	out %myPath% -> {
		Hello world
	}
}
```

# Directory

# Delete
Delete a file.
## Basic Syntaxis
```kova
	delete <path>
```
## Arguments
| Argument | Definition | 
| -------- | ---------- |
| Path | Path of the file to delete |
## Example of use
```kova
define main -> {
	delete myFile.txt
}
```