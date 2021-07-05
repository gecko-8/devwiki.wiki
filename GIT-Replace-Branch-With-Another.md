[Up](https://github.com/gecko-8/devwiki/wiki/GIT)

Note: in the following instructions we'll refer to the original main/master branch as <original main> and the branch we want to replace it with as <new main>.

1. Switch to the new main branch  
    ```git checkout <new main>```
1. Merge the original main branch into the new main branch  
    **IMPORTANT:** The "-s ours" switch makes sure we only use changes from the new main branch  
    ```git merge -s ours master```
1. Switch to the original main branch  
    ```git checkout <original main>```
1. Merge the new main branch into the existing one  
    ```git merge <new main>```
1. The main branch will now match the new one  

