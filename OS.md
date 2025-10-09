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
out <path> <derivator> {
}
```
## Arguments
| Argument | Definition | 
| -------- | ---------- |
| Path | Path of the file that will be written on |
| Derivator | -> (>) ->> (>>), just like batch|
## Example of use
```kova
define main -> {
	out %myPath% -> {
		Hello world
	}
}
```

# Where
Safe wrapper of the "where" command in batch, allowing you to save the path of your query. In case it doesn't exist, it will return an empty string.
## Basic Syntaxis
```kova
where-as <query> -> <returnVariable>
```
## Arguments
| Argument | Definition | 
| -------- | ---------- |
| path | Query |
| returnVariable | Variable that will store the result of the action |
## Example of use
```kova
define main -> {
	where-as kovac -> kovacPath
	print "kovac is on: %kovacPath%"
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