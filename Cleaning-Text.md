## Summary
The clean.h module is used for formatting raw output from students and converting the format for various other modules. This module is a dependency for a majority of the modules in this library and will be required for creating custom grading modules.

### Usage
####Functions

1. `clean(std::string&)`

   Purpose: Removes all instances of `\r\n` and replaces with `\n`

   Argument: The body of text that needs cleaning

   Return: void

2. `stringToWords(std::string)`
    
   Purpose: Break up by words

   Argument: The body of text that needs cleaning

   Return: vectorOfWords: A vector of vector of strings
       * Inner vector is a line in a body of text containing the words delimited by spaces and the outer vector  
         is a list of lines in the body of text

3. `stringToLines(std::string)`

   Purpose: Break up by line

   Argument: Body of text that needs cleaning 

   Return: vectorOfLines: A vector of strings where each string is a line of text from the input

4. `linesToString(vectorOfLines)`

   Purpose: Combine all the lines into a single string

   Argument: The body of text that needs cleaning in the form of a vector of strings where each string is a line 
   of text

   Return: The string body converted from the vector input

5. `linesToWords(vectorOfLines)`

   Purpose: Break up lines into words

   Argument: The body of text that needs cleaning in the form of a vector of strings where each string is a line 
   of text

   Return: vectorOfWords: A vector of vector of strings
       * Inner vector is a line in a body of text containing the words delimited by spaces and the outer vector is 
        a list of lines in the body of text

6. `wordsToString(vectorOfWords)`

   Purpose: Combine all the words back into a single string

   Argument: The body of text that needs cleaning in the form of a vector of vector of strings
       * Inner vector is a line in a body of text containing the words delimited by spaces and the outer vector is 
        a list of lines in the body of text

   Return: The body of text in raw form

7. `wordsToLines(vectorOfWords)`

   Purpose: Combine the words into lines

   Argument: A vector of vector of strings
       * Inner vector is a line in a body of text containing the words delimited by spaces and the outer vector is 
        a list of lines in the body of text

   Return: vectorOfLines: The body of text in the form of a vector of strings where each string is a line of 
  text 

### Example Comparison
TODO: write example


Stub Page. More documentation to come.