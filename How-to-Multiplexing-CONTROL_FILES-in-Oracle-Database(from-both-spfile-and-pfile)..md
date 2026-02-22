1.Multiplexing control file in spfile.

(a)Login to database by setting oracle environment.

(b)it will ask for database name,type PROD(cause this is only database we have right now).

(c)Login to the sqlplus with sys user.

(d)Startup (it will start your database if we have spfile).

(e)If you want to ensure your database startup with spfile or not(show parameter spfile;).

(f)Check how many control files we have in our database(show parameter control_files;).

(g)Now for multiplexing of control file,come back to $ promt and make a directory to have a path for our new control file.

<img width="855" height="703" alt="multiplexing control f" src="https://github.com/user-attachments/assets/f5ed86fa-6621-4def-a8f4-0c853470e374" />

(h)Now run query down below, giving path of all control files with new control file and scope equals to spfile,then shutdown database.

<img width="1863" height="193" alt="control file alter" src="https://github.com/user-attachments/assets/30c6fd2f-ab9f-41fe-aa0a-814ad12615ec" />

(i)Come to $ promt and copy any existing control file path to new one,startup database and can recheck the control file parameter.

<img width="879" height="493" alt="check parameter" src="https://github.com/user-attachments/assets/95b79239-57fd-48ee-9142-d87e4ca57624" />

2.How to Delete/Drop a control file?

(a)Use Alter system set control file, just give the path of control files you needed and ignore you don't need.

(b)shut the database and startup to see the changes.

<img width="1494" height="687" alt="delete control_file" src="https://github.com/user-attachments/assets/f9364a32-e211-4a13-8682-4aaf23d60aca" />

