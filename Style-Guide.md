Homework Server Style Guide
========================================

To maintain a concise and consistent code base, we'll be trying to adopt a coding style that is loose to allow easy contribution, but also tidy. To do this we've modified certain important aspects of the [Google Style Guide](http://google-styleguide.googlecode.com/svn/trunk/cppguide.xml). This is a living document and will likely change as new issues arise.

When contributing to the homework server keep the following guidelines in mind.

## General Rules

* Code should never be more than 80 characters per line

## Header Files

* Header files should have #define guards
* Only fully define a function in the class prototype if the code for the function is one line.
* C++ code can be written below the class prototype in the header file

## Commenting

* At the top of every file, put the project license
* Declaration comments describe use of the function; comments at the definition of a function describe operation.
* Comments should generally be less than 60 characters

## Naming

#### Class Names

Type or class names should begin with a capital letter and have every word after begin with a capital letter (camel casing).

```class MyClassName {...}```

#### Function Names

Global functions should be camel cased.

```void getJesseSushi();```

Member functions should be camel cased unless the access a private variable, in which case they can be the variable name
```
class GroupBreaker{
public:
	GroupBreaker();

	void attemptBreak();

	int number_of_breaks() const;

private:
	int _number_of_breaks;

}
```

### Variable Names

All variables should be lower case with underscores

```int cats_in_house = 0;```