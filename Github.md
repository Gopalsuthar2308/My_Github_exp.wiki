# git submodule

if you have common repository for different different project or you have library common for all project/repository then no need to copy paste this common repository files to every project. you can use git submodule it will add that common repository in your repository and easily you can change any files in one repository.

**Example:**

repository:1  
  commonFiles  
    - file1  
    - file2  
    - file3  

repository:2  
  project  
    - module  
    - interface  

now i want to use commonFiles in project then cd inside project,  
 cd project/  
 git submodule add <github link>  // same as git clone  

now my repository:2  
  project  
    commonFiles  
      - file1  
      - file2  
      - file3  
    -module  
    -interface  

Now you can use commonFiles in project and if you want you can change commonFiles and do commit.

What if you committed any commonFile and you want again previous code then use,  
  git submodule update  
Then do commit.  

What if you want to remove submodule then use,  
git submodule deinit -f commonFiles  
rm -rf .git/modules/commonFiles/  
rm -rf .gitmodules  
git rm -f commonFiles/  