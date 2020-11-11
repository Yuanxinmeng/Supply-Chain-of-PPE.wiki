Welcome to the Supply-Chain-of-PPE wiki!

**Name of project: **Supply-Chain-of-PPE.

**The team number:** Xinyu Ji, Mengyao Liao, Ruiting Liu, Xinmeng Yuan.

**During time:** Octomber 20,2020 - November 30,2020.


**The propuse: **user log in and log out function. User can edit stored username and password.


**The description of function:** user can log in to their account by entering username, password and verification code. There are stored user information, so the user should enter the correctly stored information. Verification code is random, the meaning of set verification to be judge the real people or machine to log in. Therefore, the entering verification code should be random and certain number. After these three information are correct, the user can log in their personal account. After loging in the account, users can edit their password and username freedomly, but the new information should follow the naming rules. If user enter vaild symbol, it will show exception. 


**The techniques: **
                    1. The operation of determine the username is repeated or not. 

                    2. Storing user information and edited information to database.

                    3. Login is to submit the user name and password to the Java background, and then query the database has this record, if there is 
                       a successful login, there is no user name or password error.

                    4. User password encryption.

                    5. Generate verification code randomly.

                    6. Catch exception.


**The working process:** 
                          Log in : The user enter username, password and certain verification code step by step. If all the information are the same of database information, the user will log in the account sucessfully. If entering the wrong password of username, the backstage will access to the database to check the information, and show the exception message "the username or password is incorrect.".

                         Edition information: After log in the account, the web will stored the user information until log out. Therefore, users can change their password and username. The old password should be entered if user want to edit the password. Before the Java backstage accesses to database, user shuould enter the correct old passord. When user finish enter the new password, the new password will be stored the database, and the old password will be instead of new password. 