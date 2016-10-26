v0.1: (Details for each version to be added soon.)  
v1.0: Toy program implementation to get used to Django and SQLite.  
v1.1:  
v1.2:  
v1.3:  
v1.4:  
v1.5:  
v1.6:  
v1.7:  
v1.8:  
v2.0: Demo version for first iteration implementing customer requirements gathered so far.  
  

To tag a version on your current branch, use  
`git tag -a v#.# -m"v#.#`  
where `#.#` is your particular version.  
  
To tag a version retroactively, use 
```
git checkout #######
GIT_COMMITTER_DATE="$(git show --format=%aD | head -1)" \
git tag -a v1.2 -m"v1.2"
git checkout master
```
where `#######` is the particular commit you want to tag with that version.  
(From a helpful [stackoverflow article](http://stackoverflow.com/questions/4404172/how-to-tag-an-older-commit-in-git).)  
  
To see all current versions, use `git tag -l` or simply `git tag`.  
  
See also: [Git Tagging Basics](https://git-scm.com/book/en/v2/Git-Basics-Tagging)