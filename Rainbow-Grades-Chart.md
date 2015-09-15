## INSTRUCTOR: Rainbow Grades Chart

1. **Export the grades from the TA grading system / database.**    

   Go to the TA grading website.  From the top menu, select "Grading Tools" -> "Generate Grade Summaries", then Click "Generate Grade Summaries".  After a brief pause you should get confirmation that it created the grade summary report for each student.  

   Those ascii text files are saved here:   
   ```/var/local/hss/courses/<semester>/<course>/reports/all_grades/<username>_summary.txt``` 

2. **Obtain the Rainbow Grades Chart Software**

    On your local computer (recommended so you can preview the results before posting), grab the software from XXXXX.  

    You'll need to edit the Makefile to insert the semester, course, & your username.

3. Obtain the per student grade summary text files from the server.  Run:

      ```make pull``` 

   This should copy those files here:

      ```grades_summary/raw_data/<username>_summary.txt```

4. **Customize**

    Modify the ```customization.txt``` file with the # of labs/hw/tests, max score per lab/hw/test, and optionally the minimum A/B/C/D cutoffs per gradeable item.  NOTE: If you do not specify the cutoffs, the system will use 90%/80%/70%/60% of the max grade.

4.  **Generate the reports**.  Run

      ```make```

     This will produce 1 master spreadsheet-like view for the instructor:

       ```grades_summary/output.html``` 

     Note: This file is automatically archived/backed up/saved with today's date here:

       ```grades_summary/all_students_summary_html/output.html_<month>_<day>_<year>.html``` 

     It will also produce 2 files per student:

       ```grades_summary/individual_summary_html/<student>_summary.html```
       ```grades_summary/individual_summary_html/<student>_priority.html```

     Examine these files.  Change ```customization.txt``` & re-run ```make``` as needed.

4.  **Upload the files to the server**.  Run:

      ```make push```

5.  Enable student viewing of these files.  Edit ```/var/local/hss/courses/<semester>/<course>/config/class.json```.  

      Change XXXXX to "true".
