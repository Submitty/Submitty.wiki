### Summary
A naive comparison between student and instructor output. Since this does a per character comparision, insertions or deletions will cause a shift in the indices being compared, so errors in the beginning will propagate and cause the entire output to be wrong. While useful for quick small output, not recommended for large bodies of text unless instructor desires to be strict on formatting of expected output.

### Usage

`&diffLine`
  
| **Expected Output**      |  **Student Output**    |
|--------------------------|------------------------|
| The Quick Brown          |  ~~The Quick Yellow~~  |
| Fox Jumped Over          |  Fox Jumped Over       |
| The Lazy Dog             |  ~~Ooops~~             |
                           |  ~~The Lazy Dog~~      |
  
DiffLine takes in the student and expected (instructor) output from a program
and compares them line by line, character by character. This is very strict on
formatting and will mark lines wrong if output is shifted as shown in the example
above. If a portion of a line is marked wrong, the student will be able to see which
part of the line was wrong in the [Diff Viewer](https://github.com/JFrei86/HWserver/wiki/Diff-Viewer)
but it will be graded as if the entire line was wrong. This comparison includes whitespace
meaning shifting of output due to white space (extra space at the end of the line, for example)
will be graded as incorrect. For more lenient grading, use diffLineNoSpace below.

`&diffLineNoSpace`
  
DiffLineNoSpace takes in the student and expected (instructor) output from a program
and compares them line by line, character by character. This is very strict on
formatting and will mark lines wrong if output is shifted as shown in the example
above. If a portion of a line is marked wrong, the student will be able to see which
part of the line was wrong in the [Diff Viewer](https://github.com/JFrei86/HWserver/wiki/Diff-Viewer)
but it will be graded as if the entire line was wrong. This comparison does not include whitespace
meaning and shifting of output due to white space (extra space at the end of the line, for example)
will be graded as if it were not there.
  
[TestResults](http://github.com/JFrei86/HWserver/wiki/TestResults) object generated
by this function shows the lines that were wrong, and the characters in each line that were
wrong. For more information, see the structure of the TestResults Object.