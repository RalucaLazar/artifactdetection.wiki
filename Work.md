### For each task we will create a branch with a representative name (eg artifact_segmentation, artifact_conversion, etc).
### For each commit, we will explain exactly what we did to avoid redundant work.
### To merge a new branch, we will follow the steps:

    * git checkout master

    * git pull --rebase

    * git log

    * git checkout 'your branch'

    * git rebase master

    * -> conflicts

    * git add -u

    * git commit -m "Merged branch... into ..."

    * git push origin 'your branch' --force

   ###  After this -> pull request from gitHub.



   