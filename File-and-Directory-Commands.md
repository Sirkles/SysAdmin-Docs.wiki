## Files and Directory ##

This page contains information regarding *blah blah blah*

### General Commands ###

| Command                    	| Explanation                                                                                                    	|
|--------------------------------------	|-----------------------------------------------------------------------------------------------	|
| ls                         	| Lists the files in the current directory                                                                       	|
| ls -l                      	| Lists files in 'long format'. Information such as exact file size, who owns the file, etc.                     	|
| ls -a                      	| Lists all files AND files that are not typically displayed when using ls - such as files that begin with a '.' 	|
| ls -g                      	| List the ownership of files and directories                                                                    	|
| mv file1 directory         	| Moves the file to the specified directory                                                                      	|
| mv oldFileName newFileName 	| Renames the oldFileName file to the new name newFileName                                                       	|
| cp fileName directoryName  	| Copies the file into the selected directory.                                                                   	|
| diff filename1 filename2   	| Compares files and shows the difference between the two.                                                       	|
| wc filename                	| outputs the number of lines/words/characters in a file                                                         	|
| mkdir dirname              	| Creates a new directory                                                                                        	|
| cd dirname                 	| Changes the current working directory to dirname                                                               	|
| pwd                        	| Prints the current working directory                                                                           	|
| grep pattern filename      	| Searches a particular file (or multiple), for the selected patter                                              	|

### (un)Compress Files ###
| Command                                	| Explanation                                                                                                                                                             	|
|----------------------------------------	|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|
| gzip filename                          	| Compresses only ONE file                                                                                                                                                	|
| gunzip filename                        	| Uncompress a file compressed by gzip command.                                                                                                                           	|
| tar -zcvf compressedDir.tar.gz dirName 	| Compesses/zips an entire directory. -c creates, -z cemporess, -v lists the files that have been added to the archive, -f store the 'archive name' (compressDir.tar.gz). 	|
| tar -zxvf compressedDir -zxvf          	| This will extract all files from the tar. -x extracts                                                                                                                   	|