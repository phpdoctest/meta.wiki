SVN keywords are used throughout the project.

These might need to be replaced with keywords that can be replaced on ```git archive``` via gitattributes.

SVN-Keywords are:

* Id - used in 2 places
* Author - Not used at all
* Date - not used at all
* File - Not used at all
* Revision - Used in 13191 places
* Source - Not used at all

Find them with ```grep --exclude-dir .git -r '\$Id\$' .``` (replace Id with whatever you look for)