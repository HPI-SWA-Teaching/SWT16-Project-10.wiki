#Naming
##instance variables
- camelCase
- choose descriptive names

##methods
- accessors named like the instance variable
  - good: maxHeight
  - bad: setMaxHeight
- default/start constants with 'default' prefix
  - good: defaultHeight
  - bad: startHeight
- camelCase
- list parameters without unnecessary fillers
  - good: createObjectForName:width:height:
  - bad: createObjectForName:withWidth:withHeight:

##classes
- with prefix 'SB'
  - good: SBClassOne
  - bad: StatBenchClassTwo

##packages
- with prefix 'StatBench-'
  - good: StatBench-PackageOne
  - bad: SBPackageTwo

#Formatting
##Spacing
- '[]' with spaces before and after code
  - [ statement1 ]
- '{}' with space before and after code
  - { 1 . 2 . 3 }
- '()' without spaces before and after code
  - 1 + (2 * 3)
- spaces before and after binary operators
  - 1 + 2
- no dot at the end of methods
- space between return operator and other statements
  - ^ 123
- space around dots separating elements in a Collection or Dictionary
  - Dictionary newFrom: { 1 -> 2 . 3 -> 4 }
  - { 1 . 2 . 3 . 4 }

##Cascades
cascade multiple calls to the same object and long methods

	self
		statement1;
		statement2;
		statement3.

	self
		thisMethod: parameter1
		isLong: parameter2
		veryLong: parameter3
		
##Asserts/Testing
###assert:equals:/deny:
good:

	self
		assert: value1 equals: value2;
		assert: boolean1;
		assert: collection1 isEmpty;
		deny: value3 = value4;
		deny: boolean2

bad:

	self
		assert: value1 = value2;
		assert: boolean1 equals: true;
		assert: collection1 size = 0;
		assert: value3 ~= value4;
		assert: boolean2 not


##ifTrue:ifFalse:
###one line
	boolean
		ifTrue: [ statement1 ]
		ifFalse: [ statement2 ]

###multiple lines
	boolean
		ifTrue: [
			statement1.
			statement2 ]
		ifFalse: [
			statement3.
			statement4 ]

##Collection blocks
###single block commands (like do:, select:, collect:)
	collection do: [ :currentElement |
		statement1.
		statement2 ]

###multiple block commands (like select:thenDo:, select:thenCollect:)
	collection select: [ :currentElement |
		boolean ]
	thenDo:  [ :currentElement |
		statement1.
		statement2 ]

###detect: blocks
	collection detect: [ :currentElement | boolean]
	ifFound: [ :currentElement |
		statement1 ]
	ifNone: [ statement2 ]

##Returning values
###returning values with blocks
good:

	^ boolean
		ifTrue: [ statement1 ]
		ifFalse: [ statement3 ]

	attribute1 := boolean
		ifTrue: [ value1 ]
		ifFalse: [ value2 ]
bad:

	boolean
		ifTrue: [ ^ statement1 ]
		ifFalse: [ ^ statement2 ]

	boolean
		ifTrue: [ attribute1 := value1 ]
		ifFalse: [ attribute1 := value2 ]

good:

	^ collection detect: [ :currentElement | 
		boolean ]
	ifFound: [ :currentElement |
		statement1 ]
	ifNone: [ statement2 ]

bad:

	collection detect: [ :currentElement |
		boolean ]
	ifFound: [ :currentElement |
		^ statement1 ]
	ifNone: [ ^ statement2 ]


good: 

	^ collection select: [ :currentElement |
		boolean ]