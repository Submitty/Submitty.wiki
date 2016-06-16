The Submitty Homework Submission System currently supports only a
PostgreSQL Database.

1. Set up the postgresql server if you do not already have one you
   plan to use


2. Make sure that the postgresql user is in the shadow group

  ``` adduser postgres shadow ```

   to use PAM authentication and then restart postgres

   ```
   service postgresql restart

3. Edit the postgres configuration in ``` /etc/postgresql/9.3/main/pg_hba.conf ```.

   Under "Put your actual configuration here" to allow connections
   from the local network:

   ```
   hostssl		all	all	192.168.56.0/24	pam
   host		all	all	192.168.56.0/24	pam
   ```

4. Create an empty database for each course, for each term.  The
   database for your course will be named ```hss_csci1200_f15```
   (replace ```csci1200``` and ```f15``` with your course id and
   term).

   ```
   FIXME: INSERT CODE
   ```




_NOTE: Add more notes on database maintenance_