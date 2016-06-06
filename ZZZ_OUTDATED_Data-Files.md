There are 5 .json data files. These files should compose of all the necessary information to display anything to the user (with the exception of test-specific data files).

**class.json**: Data regarding class as a whole [{results}/class.json]

**assignment_config.json**: Data regarding each assignment [{results}/hw1/assignment_config.json]

**user_assignment_config.json**: Data involving user for a specific assignment (due date etc.) [{results}/hw1/smithj/user_assignment_config.json]

**user_assignment_settings.json**: Data for which version the user wants to submit as the final assignment [{submission}/hw1/smithj/user_assignment_settings.json]

**submission.json**: All data about a specific user submission [{results}/hw1/smithj/1/submission.json]

## class.json
```
{
    "default_assignment":"hw1",
    "assignments": [
        {
            "assignment_id":"hw1",
            "assignment_name":"Homework 1 Text Justification",
            "released":true,
            "ta_grade_released":false
        },
        {
            "assignment_id":"lab1",
            "assignment_name":"Lab 1 Getting Started",
            "released":true,
            "ta_grade_released":false
        }
    ],
    "dev_team": [
        "dev"
    ],
    "ta_grades":true,
    "grade_summary":true,
    "download_readme":true,
    "download_files":false

}
```

## assignment_config.json
```
{
	"id": "hw1",
	"assignment_message": "",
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

## user_assignment_config.json
```
{
    "due_date":"default",
    "selected_assignment":"1"
}
```

## user_assignment_settings.json
```
{
    "selected_assignment":"1"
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
