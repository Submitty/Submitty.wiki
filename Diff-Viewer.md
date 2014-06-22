## Purpose

The diff viewer is used to display the difference between a student's solution and an instructor's solution on a webpage.

It does this by taking in the student's answer, the instructor's answer, and a file describing the line and character differences (see [difference.json](difference-file)).

## Usage

The diff viewer goes through 3 stages.

First, the two answer files (the student answer, and the instructor answer) must be loaded.

```javascript
diff.load(jsonStringStudent,jsonStringInstructor)
```

Then the difference file must be loaded.

```javascript
diff.evalDifferences(jsonArrayDifferences)
```

Then the differences can be displayed on two elements on the webpage.

```javascript
diff.display(stringElementIDStudent,stringElementIDInstructor)
```

How the diff is displayed can be customized by editing the `diff.css` file.