# Current Process

The technical issues are all solved by now. For more details have a look at the [Current Ideas](Current_Ideas)-Page on how the SVN-repositories are converted to git.

Now the technical part needs to run somewhere in the background to continually convert the new SVN content to git. For that I've asked [DigitalOcean](https:/digitalocean.com) whether they would sponsor a droplet. But it turned out, that the PHP-project still has some unused droplets from them and Rasmus thankfully provided me with access to a newly created one.

I then ran the following commands on that new droplet to get the basics installed.

```bash
sudo apt-get install git git-svn php7.3-cli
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
```

Before we clone the SVN content and push that to the git server of the PHP-Project let's create a new SSH-key and add that to the profile on master.php.net.

```bash
ssh-keygen -t RSA -f /home/heiglandreas/.ssh/heiglandreas@php.net
cat ~/.ssh/heiglandreas@php.net.pub
```

Then let's clone the first SVN content. The `doc-base`.

```bash
git svn clone -T phpdoc/doc-base/trunk -t phpdoc/doc-base/tags -b phpdoc/doc-base/branches https://svn.php.net/repository/ doc-base
cd doc-base
git gc
git remote add origin git@git.php.net:doc/base.git
# This does not work yet due to missing karma. We're working on that!
#git push origin master
```

Next step is to get the english base documentation:

```bash
cd ..
git svn clone -T phpdoc/en/trunk -t phpdoc/en/tags -b phpdoc/en/branches https://svn.php.net/repository/  en
cd en
# This will then be repeated using a cron-job
git svn fetch
git svn log --show-commit --oneline > hash.table
# git add hash.table
git gc
git remote add origin git@github.com:phpdoctest/en.git
# This does not yet work due to missing karma. We're working on that!
#git push origin master
cd ..
```

