*Welcome to the Educatify wiki!*
<br />
Git is a **distributed version-control system for tracking changes** in source code during software development. It is designed for coordinating work among programmers, but it can be used to track changes in any set of files. Its goals **include speed, data integrity**, and support for distributed, non-linear workflows.

# Learn Git Basics
Go through the image below once.
![Git Branch Flow](https://d33wubrfki0l68.cloudfront.net/95354189924469169d436136bd5d26b7536cba82/3bb2d/images/writing/git/workflow-95354189.gif)

Steps:
* ## Step 1: Create a new branch to work on
       * git branch jc_new_feature
       * git checkout jc_new_feature  
     
* ## Step 2: Write code, commit regularly
       * git add .
       * git commit -m "Description of this commit"
       * git push origin jc_feature_name 

* ## Step 3: Fetch when you're done
       * git fetch
   
* ## Step 5: Merge your changes
       git checkout master
       git merge jc_feature_name
       git push origin master