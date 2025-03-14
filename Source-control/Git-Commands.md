
Get history of commits on a branch you care about and output to a text file
```
git checkout <branch-you-care-about>
git log --pretty=format:"%h - %an [%ae], %ad `n`t`t%s`n" --graph --stat >graph.txt
```