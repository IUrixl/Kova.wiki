# Kova
Kova is a "compiled" language fully written in batch that transpiles into batch and then into .exe

## Getting started
Getting started on kova is really easy, download the lastest version of kova from this repository and make your helloworld.kova file!
```kova
define main -> {
    print "Hello world%escEM%"
}
```

## Basic tutorials


## Documentation
Kova counts with an official and up-to-date useful documentation with tons of examples for its use, including a Basic Syntaxis page. Make sure to check it out in case you need help!

## Compiler Flags
| Keyword | Definition |
| ------- | ---------- |
| --clean|  |
| --headers | Exclusively write the kova headers on the file. |
| --full | Default flag, always set on, fully compile a file. |
| --transpile | Only transpile the code to Batch without the final step. |
| --x32 | Set build architecture to x32. |
| --x64 | Set build architecture to x64. |

## Compiling multiple files into one.
Currently writting a tool in Kova for this purpouse.