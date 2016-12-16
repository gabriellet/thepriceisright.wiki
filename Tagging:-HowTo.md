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

To push your tag to the master branch, use `git push origin <tag name>`.   
To push multiple tags to the master branch, use `git push origin --tags`.   
  
See also: [Git Tagging Basics](https://git-scm.com/book/en/v2/Git-Basics-Tagging)