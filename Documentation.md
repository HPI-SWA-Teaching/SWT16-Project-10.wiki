#StatBench-IO
##SBFileParser
###Class methods
####readCSVStream: inStream header: hasHeader separator: aCharacter
With this method CSV files can be opened as a `SBTable`. `inStream` is a `ReadStream` instance that contains a  `hasHeader` is a boolean argument that specifies whether or not the given file has column names in its first line. `aCharacter` is the symbol that will be used to split the individual entries in a line.

####readCSVFile: filename header: hasHeader
See `readCSVFile: inStream header: hasHeader separator: aCharacter`. `inStream` will automatically be opened to the the file specified in `filename`. If you specify a relative path in `filename`, it will be seen as relative to the directory `Contents/Resources` of the Squeak image. You can also specify an absolute path. The separator defaults to `','` (a single comma).

####readTSVFile: filename header: hasHeader
See `readCSVFile: inStream header: hasHeader separator: aCharacter`. `inStream` will automatically be opened to the the file specified in `filename`. If you specify a relative path in `filename`, it will be seen as relative to the directory `Contents/Resources` of the Squeak image. You can also specify an absolute path. The separator defaults to `Character tab`.

####writeTable: aTable toCSVStream: fileStream header: aBoolean seperator: aCharacter
With this method `SBTable` instances can be written to a WriteStream (`fileStream`). If you specify a relative path in `filename`, it will be seen as relative to the directory `Contents/Resources` of the Squeak image. `aBoolean` (header) is a boolean argument that specifies whether or not the given file has column names in its first line. `aCharacter` is the symbol that will be used to split the individual entries in a line.

####writeTable: aTable toCSVFile: fileName header: aBoolean
See `writeTable: aTable toCSVStream: fileStream header: aBoolean seperator: aCharacter`. `fileStream` will automatically be opened to the the file specified in `filename`. If you specify a relative path in `filename`, it will be seen as relative to the directory `Contents/Resources` of the Squeak image. The separator defaults to `','` (a single comma).

####writeTable: aTable toTSVFile: fileName header: aBoolean
See `writeTable: aTable toCSVStream: fileStream header: aBoolean seperator: aCharacter`. `fileStream` will automatically be opened to the file specified in `filename`. If you specify a relative path in `filename`, it will be seen as relative to the directory `Contents/Resources` of the Squeak image. The separator defaults to `Character tab`.

#StabBench-Math
##SBNumber
###class methods

###instance methods


##SBStatFunctions
###class methods
SBStatFunctions class methods return blocks which accept a Collection as input and calculate a function on the Collection and return the result. Genrelly the input Collection should contain numerical elements. Some functions may work on other kinds of elements (such as Strings).

####min
Returns block which when executed returns the minimum of the input Collection.

####max
Returns block which when executed returns the maximum of the input Collection.

####median
Returns block which when executed returns the median of the input Collection. This median is the middle element of a Collection with an odd number of elements. If the Collection has an even number of elements the result will be the mean of the two elements in the middle.

####papeMedian
Returns block which when executed returns the median of the input Collection. This median is guaranteed to be an element of the Collection.

####mean
Returns block which when executed returns the mean of the input Collection.

####sum
Returns block which when executed returns the sum of all elements of the input Collection.

####standardDeviation
Returns block which when executed returns the standard of the input Collection.

####variance
Returns block which when executed returns the variance of the input Collection.
