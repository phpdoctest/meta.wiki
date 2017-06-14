SVN keywords are used throughout the project.

These might need to be replaced with keywords that can be replaced on ```git archive``` via gitattributes.

SVN-Keywords are:

* Id
* Author
* Date 
* File
* Revision
* Source

Find them with ```grep --exclude-dir .git -r '\$Id\$' .``` (replace Id with whatever you look for)