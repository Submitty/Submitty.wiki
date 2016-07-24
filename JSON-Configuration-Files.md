The system relies on several JSON data files to function. These files should compose of all the necessary information to display anything to the user (with the exception of test-specific data files). For demonstration purposes we assume the system has a user "smithj" and assignment "hw1". We give all paths relative to the root of a given course (ex: ```/var/local/submitty/f16/csci1100/```). Listed are first the JSON files and then examples of these JSON files. Each line is preceded by a comment in the structure of ```// [type|default] comment```

**class.json**: Data regarding class as a whole [{config}/class.json]

**\*_assignment_config.json**: Data regarding each assignment [{config}/*_assignment_config.json]

**user_assignment_settings.json**: Data for which version the user wants to submit as the final assignment as well as history of version changes [{submission}/hw1/smithj/user_assignment_settings.json]

**submission.json**: All data about a specific user submission [{results}/hw1/smithj/1/submission.json]

**form.\<gradeable_id\>.json**: The last set of data exported from the "Gradeable" form when a gradeable is created/updated. These files may be imported in bulk from the "Import From JSON" option. [{config}/form/form.\<gradeble_id\>.json] 

**.grade.timestamp**: Timestamp data about a specific user submission [{results}/hw1/smithj/1/submission.json

## class.json
```
{
    // [Array(String)|[]] array of user ids that are 'dev team' and can see/submit to unopened assignments
    "dev_team": [
        "doej",
        "clarkd"
    ],
    // [String|""] 
    "upload_message": "Message to display above the upload area to the user."
    // [Array(Object)|[]] Array of objects that represent an assignment in the system
    "assignments": [
        {
            // [String] id of the assignment, should match the id of a created gradeable in TA Grading. 
            // If this is missing, skip assignment
            "assignment_id": "hw1",
            // [String|""] name of the assignment. 
            "assignment_name": "Homework 1",
            "released": "boolean for if normal users can submit to this assignment"
            "ta_grade_released": "boolean for if to show TA grade details on submission"
            "due_date": "string timestamp for when assignment is due. Ex: 2016-07-22  23:59:59.0"
        }
    ],
    "ta_grades": "boolean for if any TA grades should be shown, regardless of individual assignment settings. defaults to true",
    "grade_summary": "boolean for showing rainbow grades to the user. defaults to true",
    "download_readme": "boolean for allowing to download the readme. Not currently used anywhere in the system.",
    "download_files": "boolean for allowing users to download all files in a submission. defaults to false."

}
```

## \*_assignment_config.json
```
{
	"id": "Id of the asisgnment, corresponds to \* in filename as well as corresponding id in class.json",
	"assignment_message": "Message to show to the user above any submission results",
	"max_submissions": 20,
	"max_submission_size": 100000,
	"auto_pts": 8,
	"points_visible": 8,
	"ta_pts": 42,
	"total_pts": 50,
	"num_testcases": 3,
	"testcases": [
	{
		"title": "Test 1 README",
		"details": "",
		"points": 2,
		"hidden": false,
		"extracredit": false,
		"visible": true,
		"points_visible": false,
	},
	{
		"title": "Test 2 Compilation",
		"details": "",
		"points": 3,
		"hidden": false,
		"extracredit": false,
		"visible": true,
		"points_visible": false,
	},
	{
		"title": "Test 3 left justify example",
		"details": "./justify.exe example.txt output.txt 16 flush_left",
		"points": 3,
		"hidden": false,
		"extracredit": false,
		"visible": true,
		"points_visible": false,
	} ]
}

```

## user_assignment_settings.json
```
{
    "active_assignment": "current active assignment. should be >= 0 where 0 is 'cancelled assignment' and > 0 are valid submissions",
    "history": [
        {
            "version": 1,
            "time": "2016-07-24 12:05:35"
        },
        {
            "version": 2,
            "time": "2016-07-24 12:06:47"
        },
        {
            "version": 3,
            "time": "2016-07-24 12:11:49"
        }
    ]
}
```

## submission.json
```
{
    "submission_number": 1,
    "points_awarded": 25,
    "submission_time": "2012-07-08 11:59:0.0",
    "testcases": [
        {
            "test_name" : "Readme",
            "points_awarded": 2,
            "message": "You have a README!"
        },
        {
            "test_name": "Compilation",
            "points_awarded": 3,
            "message" : "You were able to compile!"
        },
        {
            "test_name": "Case1",
            "points_awarded": 5,
            "diff":{
                "instructor_file":"path/from/CSCI1200",
                "student_file":"path/from/submission.json",
                "difference":"path/from/submission.json"
            }
        }
    ]
}
```

## form.[gradeable_id].json
```
{
    "gradeable_id": "gradeable1",
    "gradeable_title": "Gradeable 1",
    "ta_instructions": "Recursion must be used in each response.",
    "team-assignment": "no",
    "gradeable-type": "Numeric",
    "num-numeric-items": "5",
    "num-text-items": "1",
    "numeric-label-0": "0",
    "max-score-0": "0",
    "numeric-label-1": "1",
    "max-score-1": "25",
    "numeric-label-2": "2",
    "max-score-2": "25",
    "numeric-label-3": "3",
    "max-score-3": "25",
    "numeric-label-4": "4",
    "max-score-4": "25",
    "numeric-label-5": "5",
    "max-score-5": "5",
    "numeric-extra-5": "",
    "text-label-0": "0",
    "text-label-1": "Completeness",
    "opt-ta-messg": "no",
    "section-type": "reg-section",
    "date_grade": "07\/24\/2016 11:00:00",
    "date_released": "07\/24\/2016 11:00:00",
    "gradeable-buckets": "exam",
    "minimum-grading-group": "2"
}
```

## .grade.timestamp
```
{
  // [String] Timestamp for when the assignment is due
  "assignment_deadline"            : "Fri Jul 22 23:59:59 EDT 2016",
  // [String] Timestamp for when this version was submitted
  "submission_time"                : "Sun Jul 24 12:11:49 EDT 2016",
  // [int] Days the version is late (difference between deadline and submission time, rounded up to next day)
  "days_late_(before_extensions)"  : "2",
  // [String] timestamp on when the version entered the grading queue
  "queue_time"                     : "Sun Jul 24 12:11:49 EDT 2016",
  // [String] timestamp on when the version left the grading queue and started being graded
  "grading_began"                  : "Sun Jul 24 12:11:50 EDT 2016",
  // [String] number of seconds that the assignment was in the queue
  "wait_time"                      : "1 seconds",
  // [String] timestamp when grading for the version was finished
  "grading_finished"               : "Sun Jul 24 12:11:50 EDT 2016",
  // [String] number of seconds that the assignment took to be graded
  "grade_time"                     : "0 seconds"
}
```