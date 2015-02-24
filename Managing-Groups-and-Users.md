## Managing Groups and Users ##

### Group Commands ###

| Command                     	| Explanation                                                                         	|
|-----------------------------	|-------------------------------------------------------------------------------------	|
| groups                      	| Without parameters, this command will list what groups the current user belongs to. 	|
| groups 'username'           	| Lists the group(s) a user belongs to.                                               	|
| grep ‘groupname’ /etc/group 	| Lists the users that belong to specific group.                                      	|
| chgrp group_name fileName   	| Changes the group ownership of a file/directory                                     	|