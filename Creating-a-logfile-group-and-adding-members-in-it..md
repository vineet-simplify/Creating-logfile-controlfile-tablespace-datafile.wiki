1. We use two dynamic views v$log and v$logfile to see how many logfile groups we have in our database before making a new one.
<img width="786" height="487" alt="dynamic view v$log and v$logfile" src="https://github.com/user-attachments/assets/faa45a36-098c-4b23-ba00-8506e095ca3d" />

2. Inner join both the tables to see how many groups and members we have currently in our database.
<img width="1030" height="428" alt="inner join both the views v$log and v$logfile" src="https://github.com/user-attachments/assets/cfdde9ea-49ce-4297-bd64-9756cc44f9b8" />

3. Create a directory first from $ prompt to give a location for new logfile group.
<img width="616" height="41" alt="making a directory" src="https://github.com/user-attachments/assets/552cd51d-5f52-4dab-bbfd-a5ca5acff2f3" />

4. Now back to sql,add logfile group and a member by giving path of logfile group and name of member with size.

<img width="1154" height="529" alt="adding logfile member and group" src="https://github.com/user-attachments/assets/e21db7aa-9d4b-45b8-b91b-dff4ed2944aa" />

5.We can create add one more member also in same group but the size will same of both the members.

<img width="1003" height="543" alt="add one more logfile member in same group" src="https://github.com/user-attachments/assets/7b26e962-d961-417d-87e5-a3e6cf4101a9" />
