#If-Else
##one line
	boolean
		ifTrue: [ statement1 ]
		ifFalse: [ statement2 ]

##with more content
	boolean
		ifTrue: [
			statement1.
			statement2 ]
		ifFalse: [
			statement3.
			statement4 ]

#Collection blocks
##do: (and other single block commands such as select: and collect:)
	collection do: [ :currentElement |
		statement1.
		statement2 ]

## select: thenDo:
	collection select: [ :currentElement |
		boolean ]
	thenDo:  [ :currentElement |
		statement1.
		statement2 ]

##detect:
	collection detect: [ :currentElement | boolean]
	ifFound: [ :currentElement | statement1 ]
	ifNone: [ statement2 ]

#returning values in blocks
	^ boolean
		ifTrue: [ statement1 ]
		ifFalse: [ statement3 ]
returns statement1 when boolean is true and otherwise returns statement2

	^ collection detect: [ :currentElement | boolean]
	ifFound: [ :currentElement | statement1 ]
	ifNone: [ statement2 ]
returns statement1 when an element for which boolean evaluates to true is found and otherwise returns statement2

	^ collection select: [ :currentElement |
		boolean ]
returns all elements of collection for which boolean evaluates to true