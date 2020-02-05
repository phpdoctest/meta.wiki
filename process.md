# Current Process

The technical issues are all solved by now. For more details have a look at the [Current Ideas](Current_Ideas)-Page on how the SVN-repositories are converted to git.

Now the technical part needs to run somewhere in the background to continually convert the new SVN content to git. For that I've asked [DigitalOcean](https:/digitalocean.com) whether they would sponsor a droplet. But it turned out, that the PHP-project still has some unused droplets from them and Rasmus thankfully provided me with access to a newly created one.

I then ran the following commands on that new droplet to get the basics installed.

```bash
sudo apt-get install git git-svn php7.3-cli composer
```

Then I created a new folder in `/srv/` as the base directory of the conversion. To make it easier for others to help in that transition and to reduce bus-factor I added a new group to the system added myself to it and changed my umask to allow access to newly created files for other members of the group by running these commands:

```bash
sudo groupadd svngit
sudo usermod -g svngit heiglandreas
echo -e "umask 0002\n" > ~/.bashrc
sudo mkdir /srv/phpdocs
sudo chown heiglandreas:svngit /src/phpdocs
sudo chmod 775 /src/phpdocs
```

Now off to cloning the repos and setting up the process....

First I need a new SSH-keypair and add the public one to my github acount to be able to clone the meta-repo from the the phpdoctest-github-repo.

```bash
ssh-keygen -t RSA -f /home/heiglandreas/.ssh/heiglandreas@github.com
cat ~/.ssh/heiglandreas@github.com.pub
# Add that public key to my github account
echo -e "host github.com\nuser heiglandreas\nidentityfile /home/heiglandreas/.ssh/heiglandreas@github.com\n" > ~/.ssh/config
cd /srv/phpdocs
git clone git@github.com:phpdoctest/meta.git
cd meta
composer update
```

Before we clone the SVN content and push that to the git server of the PHP-Project let's create a new SSH-key and add that to the profile on master.php.net.

```bash
ssh-keygen -t RSA -f /home/heiglandreas/.ssh/heiglandreas@php.net
cat ~/.ssh/heiglandreas@php.net.pub
```

And we also need an up-to-date author file. 

```bash
cd /srv/phpdocs
wget https://gist.githubusercontent.com/salathe/637fb0568a3c75bad9ceee33a7ecc983/raw/c494088f5f664730e78e9cabd6ddeca22c4b9cb1/authors.map
echo<<<EOF
#!/bin/bash
echo $1 <>
EOF > authors.sh
chmod 755 authors.sh
```

Then let's clone the first SVN content. The `doc-base`.

```bash
git svn clone --authors-file=authors.map --authors-prog=/srv/phpdocs/authors.sh -T phpdoc/doc-base/trunk -t phpdoc/doc-base/tags -b phpdoc/doc-base/branches https://svn.php.net/repository/ doc-base
cd doc-base
git gc
git remote add origin git@git.php.net:doc/base.git
# This does not work yet due to missing karma. We're working on that!
#git push origin master
```

Next step is to get the english base documentation:

```bash
cd ..
git svn clone --authors-file=authors.map --authors-prog=/srv/phpdocs/authors.sh -T phpdoc/en/trunk -t phpdoc/en/tags -b phpdoc/en/branches https://svn.php.net/repository/  en
cd en
git remote add origin git@git.php.net:doc/en.git
git config diff.renameLimit 777
# This will then be repeated using a cron-job
git svn rebase
git svn log --show-commit --oneline > hash.table
# git add hash.table
git gc
git remote add origin git@github.com:phpdoctest/en.git
# This does not yet work due to missing karma. We're working on that!
#git push origin master
cd ..
```

And then let's clone the first translated language. Let's start with german as that repo is already available on git.php.net.

```batch
cd /srv/phpdocs
git svn clone --authors-file=authors.map --authors-prog=/srv/phpdocs/authors.sh -T phpdoc/de/trunk -t phpdoc/de/tags -b phpdoc/de/branches https://svn.php.net/repository/  de
cd de
git gc
git remote add upstream git@git.php.net:doc/de.git

# This needs to be done once without the `\`cat last_modified_commit\`..HEAD` 
# and can from then on be executed via a cron-task.
# Fetch the latest from SVN
git svn rebase
# Replace the revision-number with the commit-hash from the english repo.
# This needs the revision-hash-map to be up-to date! Start with the last 
# revision of the last run (We'll write that to a file later). Additionally 
# we keep a map of old hash => new hash. We need that in the next step
rm ./.transitionlog || true && git filter-branch --tree-filter '/srv/phpdocs/meta/bin/phpdocmeta replaceEnglishRevisionTag -t /srv/phpdocs/en/hash.table' --commit-filter 'echo -n "${GIT_COMMIT}," >>/srv/phpdocs/de/.transitionlog; git commit-tree "$@" | tee -a /srv/phpdocs/de/.transitionlog' `cat last_modified_commit`..HEAD
# Pack the refs. This might not be necessary but it makes things more predictable
git pack-refs
# Use the oldHash=>newHash Map to modify all the relevant metadata-files
# and replace the old hash with the new one
# Make sure to execute this command in bash as the -a flag seems not to work f.e. in zsh
while read line; do IFS="," read -ra HASH <<< $line; ../meta/bin/phpdocmeta replaceHashForRevisionInSvnRefTable -o ${HASH[0]} -r ${HASH[1]}; done < ./.transitionlog
# Remove the hash-map file
rm -rf ./.transitionlog
# Note the last changed commit for the next run
git rev-parse HEAD > last_modified_commit
# Push the changes to the upstream repo
git push upstream master
