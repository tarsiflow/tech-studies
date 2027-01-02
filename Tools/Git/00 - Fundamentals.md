## Version Control (System)
- **Version Control** = the practice of recording and managing changes to files over time
	- Allowing previous versions to be inspected, compared and recovered
	- It's not exclusive to software development. It can also manage documentation, configuration files, scripts, and other digital content.
- **Version Control System (VCS)** = it is a software that implements version control practices
	- Instead of manually maintaining copies of a project, a VCS maintains a structured history of the project
> Version control allows developers to answer questions such as: what changed in the project from v1 to v2? when was a particular change introduced? who introduced the change? what did the project look like before the change? how can an incorrect change be reversed? etc.
---
## Types of Version Control Systems
Version control systems can be classified into three major **architectural categories**.
1. **Local Version Control Systems (LVCS)**
	- Basically means the VCS maintains the version history of files on a single computer. Which means the version database and working files reside on the same machine.
	- This version control systems make version management possible without network access but doesn't provide a mechanism for coordinating multiple developers (or people in general who were suppose to work on this files)
		- Besides from being a one-person workstation system, the main limitation is that the history may be lost if the local machine fails and no backup exists.
	- Example: RCS (Revision Control SYstem)
		![[Pasted image 20270101221108.png]]
 2. **Centralized Version Control Systems (CVCS)**
	- Different from the local version control system, the centralized one introduces a central server that maintains the authoritative (main) version of the project.
	- Everyone who decides to work in the project must have a copy of the project from this server on their machines and submit their changes back to it when they are done.
	- This architecture facilitates collaboration and centralized administration. However, it introduces a dependency on the central server for operations such as submitting commits or accessing history that is not available locally.
		- If the server becomes unavailable, developers can generally continue editing their files, but some version control operations become unavailable.
	- Examples: CVS, Apache Subversion (SVN)
		![[Pasted image 20270101221126.png]]
3. **Distributed Version Control Systems (DVCS)**
	- A distributed version control system allows multiple independent repositories to exist, each maintaining its own version history.
	- When a developer performs a normal full clone of a Git repository, they obtain a local repository containing the available history, rather than merely downloading the latest version of the files.
		- This means developer can create commits, inspect history, create branches, compare versions and perform many other operations without communicating with a central server.
	- PS.: a remote server is useful for coordination and collaboration, but it's not required for Git's local version control functionality. (why it's not required for Git?)
	- Example: Git
		![[Pasted image 20270101221150.png]]
### Architectural comparison
| Characteristic          | Local         | Centralized    | Distributed              |
| ----------------------- | ------------- | -------------- | ------------------------ |
| History storage         | Local machine | Central server | Independent Repositories |
| Offline commits         | Yes           | Generally no   | Yes                      |
| Offline history access  | Yes           | Limited        | Yes                      |
| Collaboration           | Limited       | Supported      | Supported                |
| Central server required | No            | Yes            | No                       |
| Examples                | RCS           | SVN, CVS       | Git, Mercurial           |
> The fundamental distinction is where the version history resides and how repositories coordinate changes.
---
## Git
- Git is a free, open-source, distributed version control system originally created by **Linus Torvalds** in 2005 to support the development of the Linux kernel.
- It was designed around several principles: **performance**, **data integrity**, **distributed development**, **efficient branching** and **support for large projects**.
- Git is more than a collection of commands. From a technical perspective, Git can be understood as a combination of several systems/components and every Git command interacts with one or more of them:
	- **Object database** = stores file contents and project history.
	- **Reference system** = identifies important positions in history.
	- **Synchronization** = exchanges data between repositories.
	- **Commit graph** = represents relationships between versions.
	- **State management** = manages working and staged content.
	- **Command interface** = allows users to manipulate the system.
---
## Repositories
- A repository is a collection of Git-managed data containing the objects, references, configuration and other metadata necessary to maintain a project's version history.
	- It's not simply a directory containing source code.
- A typical local Git project consists of two major components:
	1. **Project files** = the files we interact directly from our working tree
	2. **`.git` file** = contains every information Git uses to manage their version history
		- It's a hidden directory created automatically when you initialize a git repository.
> In everyday terminology, developers often refer to the entire project directory as the repository (commonly abbreviated as *repo*). Technically, however, the working tree and the repository data are distinct components.
### Local and remote repositories
- **Local repository** = a repository accessible on your local machine.
- **Remote repository** = another repository that YOUR local repository can communicate with through a configured location.
	- A remote repository doesn't necessarily exist on the internet. It can exist on another server, another computer or even another directory on the same machine.
