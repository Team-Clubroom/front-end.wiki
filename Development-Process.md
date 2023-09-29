The application is developed using modified Feature model. Developers cannot commit to **develop** branch.  All features are developed in feature branches. A feature can then be merged into develop using Pull/merge request. Once a sprint is finished, **develop** branch will be merged into **main** branch.

### Branch Naming

All branches must be named using the following conventions :
 - `feature/feature-name` : use for application new features 
 - `bugfix/issue-{number}` : use for fixing application bugs / issues 

 examples :
 - feature/theme
 - bugfix/issue-154

### Developer Steps

 Developers should follow the following steps :
  - Fetch from git : `git fetch`
  - Switch to `develop` : `git switch develop`
  - Updated `develop` : `git pull develop`
  - create feature branch : `git checkout -b feature/theme`
  - Develop the specified requirements
  - commit and Push the code
  - Raise a Pull request when the code meets the **[PR Checklist]((#pr-checklist))**
  - Ask one of the team members for the review
  - Address the required review comments
  - After the review squash-merge the PR

###  PR Checklist :
- code done as per the requirements. It should meet the acceptance criteria.
- Build is passing  

