# Create repository in linux

###  1 Download and install Git for Linux :
      $ sudo apt-get install git

### 2 Configuring GitHub : 
      $ git config --global user.name "user_name"
      $ git config --global user.email "email_id"

### 3 Creating a local repository
      $ git init Mytest
      `if created successfully : Initialized empty Git repository in /home/akshay/Mytest/.git/`
      $ cd Mytest

### 4 Creating a README file to describe the repository : 
      $ gedit README
      
### 5 Adding repository : 
      $ git add README

### 6 Committing changes : 
      $ git commit -m 'add new file'

### 7 Creating a repository on GitHub
      after creating repository on git 
      $ git remote add origin https://github.com/user_name/Mytest.git 

### 8 Pushing files in local repository to GitHub repository : 
      $ git push origin master
      git push origin master

### 8 
      

