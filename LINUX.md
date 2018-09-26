Search for a package 

`apt-cache search gimp*`
***
See if package is already installed

`apt-cache policy gimp`

***
Install downloaded package

`sudo dpkg -i /pathToFile.deb`


***


Change ownership of a file

`sudo chown root:newUser theFile.txt`



Change permissions of a file

`sudo chmod 664 theFile.txt`

***


Create files

`touch file1.txt main.rat`


***


Random

- copy - cp
- remove - rm
- move - mv
- find - find . -type f -name "*.h" -perm 664 -size -1M
- find a string in a file - grep -i -n "searchString" fileToSearchIn.txt