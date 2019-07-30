Current Process so far:

```bash
mkdir gitdocs
cd gitdocs
git svn clone -T phpdoc/doc-base/trunk -t phpdoc/doc-base/tags -b phpdoc/doc-base/branches https://svn.php.net/repository/ doc-base
```

Should the ```git svn clone``` break, run ```git svn fetch``` multiple times. Have a look at [this blogpost](http://blog.endpoint.com/2010/05/continuing-interrupted-git-svn-clone.html) for more infos.

```bash
cd doc-base
git gc
git remote add origin git@github.com:phpdoctest/doc-base.git
git push origin master
```

To handle the transition I also need some files from the `meta`-repository. So let's check them out at this stage:

```bash
cd ..
git clone git@github.com:phpdoctest/meta.git
``` 

Now let's fetch the english docs

```bash
cd ..
git svn clone -T phpdoc/en/trunk -t phpdoc/en/tags -b phpdoc/en/branches https://svn.php.net/repository/  en
cd en
git svn log --show-commit --oneline > hash.table
git add hash.table
git gc
git remote add origin git@github.com:phpdoctest/en.git
git push origin master
cd ..
```

And finally let's fetch a translation.

```bash
cd ..
git svn clone -T phpdoc/de/trunk -t phpdoc/de/tags -b phpdoc/de/branches https://svn.php.net/repository/  de
cd de
git gc
git remote add upstream git@github.com:phpdoctest/de.git

# This needs to be done once without the `\`cat last_modified_commit\`..HEAD` 
# and can from then on be executed via a cron-task.
# Fetch the latest from SVN
git svn rebase
# Replace the revision-number with the commit-hash from the english repo.
# This needs the revision-hash-map to be up-to date! Start with the last 
# revision of the last run (We'll write that to a file later). Additionally 
# we keep a map of old hash => new hash. We need that in the next step
rm /tmp/gitlog || true && git filter-branch --tree-filter '/home/aheigl/projects/private/phpdoc/meta/bin/phpdocmeta replaceEnglishRevisionTag -t /home/aheigl/projects/private/phpdoc/en/hash.table' --commit-filter 'echo -n "${GIT_COMMIT}," >>/tmp/gitlog; git commit-tree "$@" | tee -a /tmp/gitlog' `cat last_modified_commit`..HEAD
# Use the oldHash=>newHash Map to modify all the relevant metadata-files
# and replace the old hash with the new one
while read line; do IFS="," read -ra HASH <<< $line; ../meta/bin/phpdocmeta replaceHashForRevisionInSvnRefTable -o ${HASH[0]} -r ${HASH[1]}; done < /tmp/gitlog 
# Remove the hash-map file
rm -rf /tmp/gitlog
# Note the last changed commit for the next run
git rev-parse HEAD > last_modified_commit
# Push the changes to the upstream repo
git push upstream master


## Not necessary anymore
#../meta/bin/phpdocmeta replaceEnglishRevisionTag -t ../en/hash.table
#git add .
#git ci -m "Replaces SVN Revisions with GIT Hashes"
```
