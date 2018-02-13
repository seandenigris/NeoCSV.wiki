A default class-side `#fromCSV` is provided. To use it, all you have to do is implement `MyClass class#>>csvFile`. The requirements of the file are currently as follows:
- `#csvFile` should return anAbstractFileReference or subclass. 
- The CSV file should begin with a header row
- NB. The system could easily be extended to allow pluggable file location(s) if needed.

Let's take the following CSV file as an example:

| Employee ID | Name | Date
|----|---|---|
1234 | Doe, John | 1/1

To tell Magritte which CSV field(s) we care about extracting, we customize Magritte descriptions with the following properties:
- `#csvFieldName` (required) - specifies the header label of the corresponding CSV column
- `#csvReader` (optional) - any special conversion from the CSV field string. In our example, the date's year is missing from the CSV and so will need to be appended before conversion (see below)

```smalltalk
descriptionDate
	<magritteDescription>
	
	^ MADateDescription new
			accessor: #date;
			propertyAt: #csvFieldName put: 'Date';
			propertyAt: #csvReader put: [ :s | (s, '/2017') asDate ];
			yourself
```