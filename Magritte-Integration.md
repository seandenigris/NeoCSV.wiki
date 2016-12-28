#Example #fromCSV

```smalltalk
fromCSV
	| file reader fields header |
	file := (FileLocator home / 'Downloads' / 'my_file.csv') readStream.
	reader := NeoCSVReader on: file.
	header := reader readHeader.
	reader recordClass: self.
	fields := self new magritteDescription children.
	header do: [ :h | 
		fields
			detect: [ :f | (f propertyAt: #csvFieldName) = h asString trimmed ]
			ifFound: [ :e | reader addFieldDescribedBy: e ]
			ifNone: [ reader addIgnoredField ] ].
	^ reader select: [ :record |	record lastName isNotNil ]
```