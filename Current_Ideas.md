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

And then create a meta-package that combines the english docs with the base-stuff

```bash
mkdir phpdoc-en
cd phpdoc-en
git init
git submodule add git@github.com:phpdoctest/doc-base.git
git submodule add git@github.com:phpdoctest/en.git
git commit -m "Initial Commit"