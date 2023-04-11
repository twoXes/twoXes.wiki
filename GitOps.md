### Git

The major difference between Git and any other VCS (Subversion and friends included) is the way Git thinks about its data. Git thinks of its data...**like a series of snapshots** of a miniature filesystem.

With Git, every time you commit, or save the state of your project, Git basically takes a picture of what all your files look like at that moment and stores a reference to that snapshot.  [source](https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F)

Most operations in Git need only local files and resources to operate — generally no information is needed from another computer on your network. Because you have the entire history of the project right there on your local disk, most operations seem almost instantaneous. 

If you want to see the changes introduced between the current version of a file and the file a month ago, Git can look up the file a month ago and do a local difference calculation, instead of having to either ask a remote server to do it or pull an older version of the file from the remote server to do it locally.

Everything in Git is checksummed before it is stored and is then referred to by that checksum. This means it’s impossible to change the contents of any file or directory without Git knowing about it. This functionality is built into Git at the lowest levels and is integral to its philosophy. You can’t lose information in transit or get file corruption without Git being able to detect it.

The mechanism that Git uses for this checksumming is a SHA-1 hash --> `24b9da6552252987aa493b52f8696cd6d3b00373`

Git stores everything in its database not by file name but by the hash value of its contents.

Git has three main states that your files can reside in: 
* modified - you have changed the file but have not committed it to your database yet.
* staged - you have marked a modified file in its current version to go into your next commit snapshot.
* committed - the data is safely stored in your local database

![image](https://user-images.githubusercontent.com/64801585/230104105-ce14d37a-3e81-466a-b762-43f3e2eef72f.png)

The **working tree** is a single checkout of one version of the project. These files are pulled out of the compressed database in the Git directory and placed on disk for you to use or modify.

The **staging area** is a file, generally contained in your Git directory, that stores information about what will go into your next commit.

The **Git directory** is where Git stores the metadata and object database for your project. This is the most important part of Git, and it is what is copied when you clone a repository from another computer

The basic Git workflow goes something like this:
* You modify files in your working tree.
* You selectively stage just those changes you want to be part of your next commit, which adds only those changes to the staging area.
* You do a commit, which takes the files as they are in the staging area and stores that snapshot permanently to your Git directory.

If a particular version of a file is in the Git directory, it’s considered **committed**. If it has been modified and was added to the staging area, it is **staged**. And if it was changed since it was checked out but has not been staged, it is **modified**.

![image](https://user-images.githubusercontent.com/64801585/230106578-354b877d-f752-4bb0-989f-ad5ed92f88ca.png)

#### Important git commands 

* `git log`
* `git config --list`

# GitOps

> GitOps takes the philosophies and approaches promised to those investing in a DevOps culture and provides a framework to start realizing the results. [source](https://www.redhat.com/en/topics/devops/what-is-gitops#:~:text=GitOps%20is%20a%20technique%20that,therefore%20be%20used%20for%20GitOps.)

DevOps is the culture (CAMS), gitOps is the practice. 

GitOps is a technique that can be applied to other infrastructure and deployment pipelines besides K8s.

GitOps practices:

* Infrastructure as Code: Git is always the source of truth on what happens in the
system
* Code changes always go through an automated process
* Deployments, tests, and rollbacks controlled through Git flow
* Integration with secrets providers
* No hand-rolled deployments: If you want to change the state you need to perform a Git operation such as creating a commit or opening a pull request

Specifically for Kubernetes, GitOps says that you must not use `kubectl` to change the cluster state in an ad hoc manner. Instead, the desired state should be defined within GitOps tools at any moment.

![image](https://user-images.githubusercontent.com/64801585/230459565-57d6177e-a49e-4744-9301-a12e7f98f10e.png)

![image](https://user-images.githubusercontent.com/64801585/230459602-c5ae6f9e-59a3-45dc-b694-d862d7864eee.png)

![image](https://user-images.githubusercontent.com/64801585/230460175-f6589069-0c30-4b8c-a180-c9535b4e0c1f.png)




#### Important GitOps Admin

* Git Commit Message Template
* Git [Tagging](https://git-scm.com/book/en/v2/Git-Basics-Tagging) (lightweight vs annotated (prefer annotated)) 
* Branch Name Templates 
* Branch Rules 
  * Protected Branches 
  * Allowed to Merge list (example - role or group) 
  * Allowed to Push list
* [Branching Strategies/Workflows](https://git-scm.com/book/en/v2/Git-Branching-Branching-Workflows)  (example [Trunk](https://trunkbaseddevelopment.com/) vs Long Running Branches)
* Prefer Merge or [Rebase](https://git-scm.com/book/en/v2/Git-Branching-Rebasing)?
* Code Owner Setup 
* Signed Commits [with GPG](https://docs.gitlab.com/ee/user/project/repository/gpg_signed_commits/) [with SSH](https://docs.gitlab.com/ee/user/project/repository/ssh_signed_commits/)

#### Links

- [GitOps Working Group](https://github.com/cncf/tag-app-delivery/tree/main/gitops-wg) 
- [OpenGitOps](https://github.com/open-gitops)
- [Flux](https://fluxcd.io/flux/get-started/)
- [Git Workflows](https://docs.gitlab.com/ee/topics/gitlab_flow.html)
  * [Github Flow](https://docs.github.com/en/get-started/quickstart/github-flow)
  * [Gitlab Flow](https://docs.github.com/en/get-started/quickstart/github-flow)
  * [Trunk](https://trunkbaseddevelopment.com/)
  * [Visualizing Git](https://git-school.github.io/visualizing-git/) 