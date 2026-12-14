DELETED BRANCHES - recovery record

Each file deleted-branches-YYYY-MM-DD.txt lists, per project, the branches that were KEPT and the branches DELETED from origin on that date (owner rule: keep main and the three latest branches by commit date). Every DELETE line carries the commit hash the branch pointed at.

To get a deleted branch back:  git branch <name> <hash>   then   git push origin <name>
(The tips were also kept locally under a refs/ namespace named in each file's first line.)
