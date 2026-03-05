> [Learning](https://mackcloud.mackenzie.br/gitlab/fci/learning)>[git](https://mackcloud.mackenzie.br/gitlab/fci/learning/-/tree/main/git?ref_type=heads)>git-basic-workflow
# Git tutorial - git basics
In this tutorial we will run through the most basic git workflow to explore the most. 
1. Create a repository
    > `git init`  
    ![git init print](images/gitTutorialInit.png)

2. Create a file and adding content to it. In the terminal it can be done like this:
    > ```bash
    > touch file.md
    > echo "This is the 1st version of the file" > file.md
    > cat file.md
    > ```
    ![file creation print](images/gitTutorialFileCreation.png)

3. Stage the file
    > `git add file.md`  

4. Check the addition of the file
    > `git status`  
    ![git status print 1](images/gitTutorialStatus2.png)

5. Commit the changes with a message
    > `git commit -m "message"`  
    ![git commit print 1](images/gitTutorialCommit1.png)

6. Modify the file's content. I will do withit echo...
    > `echo "This is the 2nd version of the file, with added content" > file.md`  
    ![file modification print](images/gitTutorialFileModification.png)

7. Stage the file
    > `git add file.md`  

8. Check the addition of the file
    > `git status`  
    ![git status print 1](images/gitTutorialStatus2.png)

9. Commit the changes with a message
    > `git commit -m "another message"`  
    ![git commit print 2](images/gitTutorialCommit2.png)

10. Look at the difference between commits
    > `git diff HEAD~1 HEAD`  
    ![git diff print](images/gitTutorialDiff.png)

11. Look at the current file's content
    > `cat file.md`  
    ![File before restoration](images/gitTutorialFileCheck.png)

12. Restore changes from previous commit
    > `git restore file.md --source HEAD~1`  

13. Check the file's content
    > `cat file.md`  
    ![File after restoration](images/gitTutorialRestore.png)
