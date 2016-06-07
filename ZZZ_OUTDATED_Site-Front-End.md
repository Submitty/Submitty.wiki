## Overview
1. The user lands at public/index.php.  Private/controller/homework.php is required (think run).
2. Private/controller/homework.php calls functions in private/model/homework_model_functions.php to get data.
3. Private/controller/homework.php uses this data to render private/view/homework.php which displays html

## General Viewing Detailed
1. The user lands at public/index.php.  Login credentials are verified and a php session is created for the user.
2. Public/index.php requires (runs) the appropriate controller.  In this case, private/controller/homework.php is required because no "page" GET variable was used.
3. Private/controller/homework.php gets the class configuration data by calling functions in private/model/homework_model_functions.php.  See [Class.json](https://github.com/Submitty/Submitty/wiki/Data-Files#classjson).
4. Private/controller/homework.php determines which assignment to display.  This may be requested by the user using the "assignment_id" GET variable.  (Similarly the assignment version using the "assignment_version" GET variable)
5. Private/controller/homework.php gets the assignment data by calling functions in private/model/homework_model_functions.php.  See [assignment_config.json](https://github.com/Submitty/Submitty/wiki/Data-Files#assignment_configjson) and [submission.json](https://github.com/Submitty/Submitty/wiki/Data-Files#submissionjson).
6. Private/controller/homework.php sends the data to private/view/homework.php to render the html 

## Uploading an Assignment
1. The user clicks "Upload" after selecting a file to upload.  This directs the user to public/index.php with GET["page"] = "upload".  The file is sent as a POST variable.
2. Login credentials are checked by public/index.php and private/controller/upload.php is required since GET["page"] = "upload".
3. Private/controller/upload.php does appropriate checks and calls upload_homework in private/model/homework_model_functions.php
4. Private/model/homework_model_functions.php extracts the file and moves it into the appropriate folder in the Class directory structure (see [Directory Structure](https://github.com/Submitty/Submitty/wiki/Directory-Structure)).
5. Private/controller/upload.php redirects the user back to the homepage (see [General Viewing Detailed](https://github.com/Submitty/Submitty/wiki/Site-Front-End#general-viewing-detailed) #1).