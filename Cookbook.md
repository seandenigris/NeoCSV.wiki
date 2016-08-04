# Just spit out Arrays of values
```Smalltalk
file := (aFileLocator home / 'file.csv') readStream.

"skip irrelevant lines"
file
	nextLine;
	nextLine.

reader := NeoCSVReader on: file.

reader
	emptyFieldValue: ''; "instead of nil"
	addIgnoredField;
	addField;
	upToEnd
```
