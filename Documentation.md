#ArbitraryPrecisionFloat
##ArbitraryPrecisionFloat
###instance methods
####asString
Prints the contents formatted as Smalltalk-Float (may become unprecise) as String.

#Kernel-Numbers
##Number
###class methods
These methods are StatBench-Math extensions.
####isStringANumber: aString
Returns whether or not `aString` can be interpreted as a number.

####readArbitraryPrecisionFloatFrom: aString
Returns an ArbitraryPrecisionFloat with the value of `aString` if aString is a Float value. Otherwise returns the default `Number>>readFrom:`.

#StatBench-Data
##SBTable
###Class methods
####indexCollectionFor: yValues
Returns a Collection which contains the elements 1..n with n = yValues size.

###Instance methods
####detectFactorsForColumn: aColumn
Returns boolean whether or not the Column with the index `aColumn` is a factor and returns nil if the column does not exist.

####maxForColumn: aColumn
This method returns the maximum value for the column with the index `aColumn` and returns nil if the column does not exist or does not contain only numbers.

####minForColumn: aColumn
This method returns the minimum value for the column with the index `aColumn` and returns nil if the column does not exist or does not contain only numbers.

####meanForColumn: aColumn
This method returns the mean value for the column with the index `aColumn` and returns nil if the column does not exist or does not contain only numbers.

####medianForColumn: aColumn
This method returns the median of the column with the index `aColumn` and returns nil if the column does not exist or does not contain only numbers.

For more information about the median see SBStatFunctions>>median.

####inSetMedianForColumn: 
This method returns the Median (which is in the Dataset not a average between two median values) of the column with the index `aColumn` and returns nil if the column does not exist or does not contain only numbers.

For more information about the inSetMedian see SBStatFunctions>>inSetMedian.

####standardDeviationForColumn: aColumn
This method returns the standard deviation of the column with the index `aColumn` and returns nil if the column does not exist or does not contain only numbers.

####varianceForColumn: aColumn
This method returns the variance for the column with the index `aColumn` and returns nil if the column does not exist or does not contain only numbers.

####printToTranscript
This method prints the contents of the `SBTable` to the Transcript.

####addColumnIfAbsent: columnIndex toRow: rowIndex
This method adds a new column with index `columnIndex` into the row `rowIndex` and fills the new column with nil. Every not existing column between the maximum column of `rowIndex` and `columnIndex` are filled with nil.

####addColumnIfAbsent: columnIndex toRow: rowIndex value: aValue
Adds a new column with index `columnIndex` to the row `rowIndex` (see SBTable>>addColumnIfAbsent: columnIndex toRow: rowIndex) and fills the new entry with `aValue`. If the column does not exist in the given row, the column will be extended to fit the new size (e.g. row with length of 1 and `columnIndex` = 3 => 2 columns will be added to the row).

####addColumnIfAbsent: columnIndex toRow: rowIndex value: aValue raw: aBoolean
If `aBoolean` is true `aValue` will be inserted as is otherwise a `SBNumber` with the value of `aValue` will be inserted at the given position (see SBTable>>addColumnIfAbsent: columnIndex toRow: rowIndex withValue: aValue).

####addRowIfAbsent: rowIndex
This method adds a new row with the index `rowIndex` to the table. If `rowIndex` is out of bounds then <`rowIndex` - current number of rows> many empty rows will be added.

####addRowWithSize: rowSize
This method adds a new row to the table with the size `rowSize`.

####addRows: rowNumber size: rowSize
This method adds `rowNumber` many rows with the size `rowSize` (see SBTable>>addRowWithSize: rowSize).

####count: aValue inColumn: aColumn
This method returns the number of occurrences of `aValue` in the column with the index `aColumn`.

####searchForAll: aValue inColumn: aColumn
This method returns a Dictionary of the row index pointing to the row where the column with the index `aColumn` contains the value `aValue`.

####searchForFirst: aValue inColumn: aColumn
This method returns the first occurrence of a row where the value at the column with the index `aColumn` equals `aValue`.

####searchForLast: aValue inColumn: aColumn
This method returns the last occurrence of a row where the value at the column with the index `aColumn` equals `aValue`.

####does: aValue existInColumn: aColumn
Returns whether or not the column with the index `aColumn` contains `aValue`.

#StatBench-Math
##SBStatFunctions
###class methods
SBStatFunctions class methods return blocks which accept a Collection as input and calculate a function on the Collection and return the result. Genrelly the input Collection should contain numerical elements. Some functions may work on other kinds of elements (such as Strings).

####min
Returns block which when executed returns the minimum of the input Collection.

####max
Returns block which when executed returns the maximum of the input Collection.

####median
Returns block which when executed returns the median of the input Collection. This median is the middle element of a Collection with an odd number of elements. If the Collection has an even number of elements the result will be the mean of the two elements in the middle.

####inSetMedian
Returns block which when executed returns the median of the input Collection. This median is guaranteed to be an element of the Collection.

####mean
Returns block which when executed returns the mean of the input Collection.

####sum
Returns block which when executed returns the sum of all elements of the input Collection.

####standardDeviation
Returns block which when executed returns the standard of the input Collection.

####variance
Returns block which when executed returns the variance of the input Collection.

#StatBench-Diagrams
##SBDiagram
###Class methods
####newBarDiagram
Creates a SBDiagram with a SBBarStrategy.

####newLineDiagram
Creates a SBDiagram with a SBLineStrategy.

####newScatterDiagramColorValues: colorCollection
Creates a SBDiagram with a SBScatterStrategy. `colorCollection` will be used as Collection for the colouring of the points.

###Instance Methods
####exportDiagramAsPNG
Exports its current content to a .png with a timestamp as its name.

####exportDiagramAsPNGNamed: fileName
Exports its current content to a .png with the specified name.

##SBDrawStrategy
Superclass of different DrawStrategies to draw different kinds of diagrams. Subclasses need to overwrite `drawDiagram` which draws the diagram content. This class itself should not be instantiated.
###Instance methods
####draw: domainCollection function: functionCollection at: aPoint
Draws a diagram on a Canvas which starts at `aPoint` which should be the position of the caller. The arguments `domainCollection` and `functionCollection` specify the values to draw. `domainCollection` should be a Collection of x-values and `functionCollection` a Dictionary following the rule: x-value -> Collection of y-values.

#StatBench-IO
##SBFileParser
###Class methods
####readCSVStream: inStream header: hasHeader separator: separator
With this method CSV files can be opened as a `SBTable`. `inStream` is a `ReadStream` instance that contains CSV data. `hasHeader` is a boolean argument that specifies whether or not the given file has column names in its first line. `aCharacter` is the symbol that will be used to split the individual entries in a line.

####readCSVFile: filename header: hasHeader
See `readCSVStream: inStream header: hasHeader separator: separator`. `inStream` will automatically be opened to the the file specified in `filename`. If you specify a relative path in `filename`, it will be seen as relative to the directory `Contents/Resources` of the Squeak image. You can also specify an absolute path. The separator defaults to `','` (a single comma).

####readTSVFile: filename header: hasHeader
See `readCSVStream: inStream header: hasHeader separator: separator`. `inStream` will automatically be opened to the the file specified in `filename`. If you specify a relative path in `filename`, it will be seen as relative to the directory `Contents/Resources` of the Squeak image. You can also specify an absolute path. The separator defaults to `Character tab`.

####writeTable: aTable toCSVStream: outStream header: hasHeader separator: separator
With this method `SBTable` instances can be written to a `StandardFileStream` (`fileStream`). If you specify a relative path in `filename`, it will be seen as relative to the directory `Contents/Resources` of the Squeak image. `aBoolean` (header) is a boolean argument that specifies whether or not the given file has column names in its first line. `aCharacter` is the symbol that will be used to split the individual entries in a line.

####writeTable: aTable toCSVFile: fileName header: aBoolean
See `writeTable: aTable toCSVStream: outStream header: hasHeader separator: separator`. `fileStream` will automatically be opened to the the file specified in `filename`. If you specify a relative path in `filename`, it will be seen as relative to the directory `Contents/Resources` of the Squeak image. The separator defaults to `','` (a single comma).

####writeTable: aTable toTSVFile: fileName header: aBoolean
See `writeTable: aTable toCSVStream: outStream header: hasHeader separator: separator`. `fileStream` will automatically be opened to the file specified in `filename`. If you specify a relative path in `filename`, it will be seen as relative to the directory `Contents/Resources` of the Squeak image. The separator defaults to `Character tab`.

#StatBench-UI
##SBDiagramWindow
###Class methods
The following methods will open a System Window with a Morph displaying a diagram as its content.
####openBarDiagramWithTable: aTable xColumn: xIndex yColumn: yIndex
Opens bar diagram with the given values. The values for the given columns (`xIndex`, `yIndex`) will be automatically extracted and used for the values on the X and Y axes.

####openBarDiagramWithTable: aTable yColumn: yIndex
See `openBarDiagramWithTable: aTable xColumn: xIndex yColumn: yIndex`. The values for the given column (`yIndex`) will be automatically extracted and used for the values Y axis. The X values will be incrementing integers, starting at 1. The type (`aSymbol`) defaults to `#bar`.

####openLineDiagramWithTable: aTable xColumn: xIndex yColumn: yIndex
Opens line diagram with the given values. The values for the given columns (`xIndex`, `yIndex`) will be automatically extracted and used for the values on the X and Y axes.

####openLineDiagramWithTable: aTable yColumn: yIndex
See `openLineDiagramWithTable: aTable xColumn: xIndex yColumn: yIndex`. The values for the given column (`yIndex`) will be automatically extracted and used for the values Y axis. The X values will be incrementing integers, starting at 1.

####openScatterDiagramWithTable: aTable xColumn: xIndex yColumn: yIndex colorColumn: colorIndex
Opens scatter plot with the given values. The values for the given columns (`xIndex`, `yIndex`) will be automatically extracted and used for the values on the X and Y axes. `colorIndex` specifies the column after which the entries will be coloured. Two points (x,y) will have the same color if their corresponding value in the column specified by colorIndex is equal.

####openScatterDiagramWithTable: aTable yColumn: yIndex colorColumn: colorIndex
See `openScatterDiagramWithTable: aTable xColumn: xIndex yColumn: yIndex colorColumn: colorIndex`. The values for the given column (`yIndex`) will be automatically extracted and used for the values Y axis. The X values will be incrementing integers, starting at 1.

##SBTableWindow
###class methods
####openTable: aTable
Opens a `SystemWindow` which contains a `SBTableDisplay` with the table as its contents. This `SBTableDisplay` contains the contents of the table with the column names if these exist. It also calculates and displays min, max, mean, inSetMedian, standardDeviation and variance for every column that contains only numbers. The minimum of each column will be highlighted green, the inSetMedian will be highlighted yellow and the maximum will be highlighted red.

Also returns the Instance which has the SystemWindow as its instance variable.

###instance methods
####updateContent
Refills the `SBTableDisplay` contents with the current contents of the set table (with which the `SBTableWindow` was openend). The statistical values will also be recalculated. Used if the table contents are changed.

##SBTableUI
###class methods
####open
Opens a small UI built with the ToolBuilder to display csv/tsv-files in a SBTableWindow.