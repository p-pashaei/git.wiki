### 1 Create new branch 
      $ git checkout -b branchtest
        * checkout : change branch 
        * -b : new branch
### 2 Add and Remove File in Branch : 
      $ getit bfile
      $ git rm samplefile

### 3 Add and Commit :
      $ git add bfile
      $ git commit -m 'add new file in branch'
      $ git commit -m 'remove sample file' 

### 4 Changa branch and merge : 
    $ git checkout master
    $ git merge branchtest
      * add  branch with master
    $ git branch -d branchtest
      * remove branch branchtest

