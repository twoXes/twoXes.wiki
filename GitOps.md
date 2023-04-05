# Git

The major difference between Git and any other VCS (Subversion and friends included) is the way Git thinks about its data. Git thinks of its data...**like a series of snapshots** of a miniature filesystem. With Git, every time you commit, or save the state of your project, Git basically takes a picture of what all your files look like at that moment and stores a reference to that snapshot.  [source](https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F)

Most operations in Git need only local files and resources to operate — generally no information is needed from another computer on your network. Because you have the entire history of the project right there on your local disk, most operations seem almost instantaneous. If you want to see the changes introduced between the current version of a file and the file a month ago, Git can look up the file a month ago and do a local difference calculation, instead of having to either ask a remote server to do it or pull an older version of the file from the remote server to do it locally.

Everything in Git is checksummed before it is stored and is then referred to by that checksum. This means it’s impossible to change the contents of any file or directory without Git knowing about it. This functionality is built into Git at the lowest levels and is integral to its philosophy. You can’t lose information in transit or get file corruption without Git being able to detect it.

The mechanism that Git uses for this checksumming is a SHA-1 hash --> `24b9da6552252987aa493b52f8696cd6d3b00373`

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