Author: Jacob Conner
# Create User
The Expert Advice form allows experts to create logins for other experts through the Create User form. This form consists of a username field and two password fields to confirm the password is typed correctly. This form will not submit and create a new user unless all three feeds are filled out. If the submit button is pushed when one of the fields is still empty, an error message is displayed. 
If all three fields are filled out, but the passwords do not match, an error is presented to the user advising the passwords do not match and will not add the user to the API until that is corrected. 
![User Form password mismatch](https://github.com/egriffit/f21-silver/blob/main/documentation/images/expertform/user%20form%20mismatch.png)
In order to avoid exceptionally short passwords, the user form requires the password to consist of 7 or more characters. If the user attempts to create a user with a password that is too short, then an error message is presented to the user.
![User Form password too short](https://github.com/egriffit/f21-silver/blob/main/documentation/images/expertform/user%20form%20too%20short.png)
If the passwords match, are long enough and all fields are filled out then the Create User form  will attempt to add the user to the API. If the user already exists, then an error message will be displayed showing the User already exists. 
![User Form exists](https://github.com/egriffit/f21-silver/blob/main/documentation/images/expertform/user%20form%20success%20exist.png)
If the user does not exist, the passwords match, are long enough and all fields are filled out, then the user is added to the Advice API and a message advising the user was successfully created is displayed to the user. 
![User form success](https://github.com/egriffit/f21-silver/blob/main/documentation/images/expertform/user%20form%20success.png)
