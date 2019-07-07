
###  1 Download and install Git for Linux :
      $ sudo apt-get install git

### 2 Configuring GitHub : 
      $ git config --global user.name "user_name"
      $ git config --global user.email "email_id"

### 3 Creating a local repository
      $ git init Test
      * if created successfully : Initialized empty Git repository in /home/akshay/Test/.git/ 
      $ cd Test

### 4 Creating a README file to describe the repository : 
      $ gedit README
      $ gedit samplefile
      
### 5 Adding repository and Committing changes : 
      $ git add README
      $ git commit -m 'add README file'
      $ git add samplefile
      $ git commit -m 'add samlefile'      

### 6 Creating a repository on GitHub
      after creating repository on git 
      $ git remote add origin https://github.com/user_name/Mytest.git 

### 7 Pushing files in local repository to GitHub repository : 
      $ git push origin master

      
