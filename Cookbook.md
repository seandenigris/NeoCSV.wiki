# Just spit out Arrays of values
```Smalltalk
file := (aFileLocator home / 'file.csv') readStream.

"skip irrelevant lines"
file
	nextLine;
	nextLine.

reader := NeoCSVReader on: file.

reader
	"Next three lines are examples of converting fields to specific types; skip them if raw strings are okay"
	emptyFieldValue: ''; "instead of nil"
	addIgnoredField;
	addField;
	upToEnd
```
