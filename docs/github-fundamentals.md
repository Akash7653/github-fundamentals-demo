
# GitHub Fundamentals Documentation

## 1. Introduction to Git and GitHub

Git is a distributed version control system used to track changes in source code.

GitHub is a cloud-based platform that uses Git to help developers store code, manage projects, and collaborate with other developers.

### Purpose of GitHub
- Store and manage source code.
- Track project changes.
- Collaborate with team members.
- Review code before merging.
- Manage bugs and project tasks.

## 2. GitHub Fundamentals and Terminology

### Repository
A repository is a storage location for project files, source code, and documentation.

Repositories can be:
- Public: Visible to everyone.
- Private: Accessible only to authorized users.

### Branch
A branch is an independent line of development. It allows developers to work on features without directly changing the main branch.

Example:
- main
- feature/login
- feature/docs-update

### Commit
A commit is a saved snapshot of changes made to project files. Each commit contains a message describing the changes.

Example:
`git commit -m "Add GitHub documentation"`

### Pull Request
A Pull Request (PR) allows developers to propose changes from one branch into another branch for review and merging.

### Issues
Issues are used to track bugs, improvements, tasks, and feature requests.

### README
A README file provides important information about a repository, including its purpose, setup instructions, features, and usage.

## 3. Key GitHub Features

| Feature | Purpose |
|---|---|
| Repositories | Store project files |
| Branches | Manage independent development |
| Commits | Record changes |
| Pull Requests | Review and merge changes |
| Issues | Track tasks and bugs |
| Discussions | Communicate with the community |
| Actions | Automate development workflows |
| Projects | Organize and track project tasks |
| Wiki | Maintain project documentation |

## 4. GitHub User Roles and Permissions

GitHub provides different repository access levels.

| Role | Permissions |
|---|---|
| Read | View and discuss repository content |
| Triage | Manage issues and pull requests |
| Write | Push changes and contribute code |
| Maintain | Manage repository without sensitive administrative access |
| Admin | Full repository control, including settings and access management |

Repository administrators can assign appropriate permissions to collaborators based on their responsibilities.

## 5. Basic Repository Management Workflow

A typical development workflow involves:

1. Create or access a repository.
2. Create a new feature branch.
3. Make changes to project files.
4. Commit the changes.
5. Push the branch to GitHub.
6. Create a Pull Request.
7. Review the proposed changes.
8. Merge the Pull Request into the main branch.

## 6. Step-by-Step GitHub Operations

### Creating a Repository
1. Log in to GitHub.
2. Click the New Repository option.
3. Enter a repository name.
4. Add a description.
5. Select Public or Private.
6. Click Create Repository.

### Creating a Branch
1. Open the repository.
2. Click the branch selector.
3. Enter a new branch name.
4. Select Create Branch.

### Making a Commit
1. Open a file in the repository.
2. Click the Edit button.
3. Make the required changes.
4. Enter a commit message.
5. Select the branch for committing.
6. Click Commit Changes.

### Creating a Pull Request
1. Push your feature branch.
2. Open the Pull Requests tab.
3. Click New Pull Request.
4. Select the base and compare branches.
5. Add a title and description.
6. Click Create Pull Request.

### Merging a Pull Request
1. Open the Pull Request.
2. Review the changed files.
3. Check for merge conflicts.
4. Click Merge Pull Request.
5. Confirm the merge.

### Creating an Issue
1. Open the repository.
2. Select the Issues tab.
3. Click New Issue.
4. Enter a title and description.
5. Assign labels if required.
6. Click Submit New Issue.

## 7. Basic Git Commands

| Command | Description |
|---|---|
| `git init` | Initialize a Git repository |
| `git clone URL` | Copy a remote repository |
| `git status` | Check working tree status |
| `git add .` | Stage changes |
| `git commit -m "message"` | Save changes |
| `git branch` | List branches |
| `git switch -c branch-name` | Create and switch branches |
| `git switch main` | Switch to main branch |
| `git push` | Upload commits to remote |
| `git pull` | Fetch and integrate remote changes |
| `git log` | View commit history |

## 8. Common Git Errors and Solutions

### Merge Conflicts
**Problem:** Two branches contain conflicting changes.

**Solution:** Open the affected files, resolve the conflicting sections, and commit the resolved changes.

### Authentication Failed
**Problem:** Git cannot authenticate with the remote repository.

**Solution:** Verify your GitHub credentials and configure an appropriate authentication method, such as a personal access token or SSH key.

### Nothing to Commit
**Problem:** Git reports that there are no changes to commit.

**Solution:** Run `git status` and verify whether any files have been modified or staged.

### Push Rejected
**Problem:** The remote branch contains changes that are missing locally.

**Solution:** Fetch and integrate the remote changes before pushing again.

## 9. Team Collaboration Workflow

In a team environment:

- Developers work on separate feature branches.
- Changes are committed with meaningful messages.
- Pull Requests are created for code review.
- Team members review and suggest improvements.
- Approved changes are merged into the main branch.
- Issues and Projects help track development tasks.

## 10. Conclusion

GitHub helps developers manage source code, track changes, collaborate with team members, and maintain organized software development workflows.

Understanding repositories, branches, commits, pull requests, issues, and permissions provides a strong foundation for working on real-world software projects.
