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
