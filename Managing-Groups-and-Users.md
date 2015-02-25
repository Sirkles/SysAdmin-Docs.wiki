## Managing Groups and Users ##

### Group Commands ###

| Command                     	| Explanation                                                                         	|
|-----------------------------	|-------------------------------------------------------------------------------------	|
| groups                      	| Without parameters, this command will list what groups the current user belongs to. 	|
| groups 'username'           	| Lists the group(s) a user belongs to.                                               	|
| grep ‘groupname’ /etc/group 	| Lists the users that belong to specific group.                                      	|
| ls -g                       	| List the ownership of files                                                         	|
| chgrp group_name fileName   	| Changes the group ownership of a file/directory                                     	|
| groupadd 'groupname'                               	| Creates a new group with the given name.                                                                                                                                                                     	|
| delgroup 'groupname'                               	| Deletes a group (must remove users from group first). 
### Managing Users ###

In order to easily manage users, we recommend installing adduser. (_apt-get install adduser_) 


**User Management Commands**

| Command                                            	| Explanation                                                                                                                                                                                                  	|
|----------------------------------------------------	|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|
| adduser 'username'                                 	| Basic command that will create a new user. While this works, it is not recommended. Using adduser without any options will by default create a new group with the users name. See below for recommended use. 	|
| adduser –home /home/username –g groupname username 	| Creates a user, select home directory, and add to specific group.                                                                                                                                            	|
| usermod –a –G ‘groupname’ ‘username'               	| Adds an existing user to an existing group                                                                                                                                                                   	|                                                                                                                                               	|
| passwd                                             	| A prompt will display allowing the user to change their  password.                                                                                                                                           	|
| passwd 'Josh'                                      	| This will allow the current user to change the password of user Josh.                                                                                                                                        	|

TODO: Discuss UMASK, Sticky Bits