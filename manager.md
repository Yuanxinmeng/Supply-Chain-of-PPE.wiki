**Name of project: **Supply-Chain-of-PPE. 
The team number: Xinyu Ji, Mengyao Liao, Ruiting Liu, Xinmeng Yuan. 
During time: Octomber 20,2020 - November 30,2020.

**The propuse: **manager log in and log out function.

**The description of function:** manger can log in to their account by entering uaername, password. There are stored manger information, so the manger should enter the correctly stored information. After these information are correct, the user can log in the page of manager. Meanwhile, manager can get the list of users' information.

**The techniques: **1. The operation of determine the username is repeated or not. 
2. Storing manager information and edited information to database. 3. Login is to submit the user name and password to the Java background, and then query the database has this record, if there is a successful login, there is no user name or password error. 
4. Manager password encryption. 
5. Generate verification code randomly. 6. Catch exception.

**The working process:** The manager enter username and password. If all the information are the same of database information, the manger will log in the account sucessfully. If entering the wrong password of username, the backstage will access to the database to check the information, and show the exception message "the username or password is incorrect.".
The manage can change the password and username of users. The same operation of the last steps.