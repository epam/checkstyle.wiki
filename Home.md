### Hello EPAMer!
This page will help you to start contributing to Checkstyle.

1. Make sure you have shared your github account with one of admins to get write access to EPAM's fork of Checkstyle (https://github.com/epam/checkstyle). 
2. Please start with reading common guidelines:
- http://checkstyle.sourceforge.net/contributing.html
- http://checkstyle.sourceforge.net/beginning_development.html
- clone project to use fork **epam/checkstyle** as **origin** and **checkstyle/checkstyle** as **upstream** (for pull-requests):

        git clone git@github.com:epam/checkstyle.git
        git remote add upstream git@github.com:checkstyle/checkstyle.git

- http://checkstyle.sourceforge.net/idea.html
- http://checkstyle.sourceforge.net/writingchecks.html
- other pages can also be useful, but are optional at the beginning
3. Get yourself an issue to work on:
- use this link https://github.com/checkstyle/checkstyle/issues?q=is%3Aopen+is%3Aissue+label%3Aapproved+no%3Aassignee , it shows all approved issues which has no assignee
- if the issue you chose has a comment like "I am on it" from somebody, please consult with an admin whether you can take it
- if you are not sure what issue you should take please consult an admin
- as you start working on an issue please write "I am on it" comment, so that other people do not also take the same issue (you can be assigned to an issue by means of github only when you become a collaborator)
- you can also finish abandoned PRs: https://github.com/checkstyle/checkstyle/pulls?q=is%3Aopen+is%3Apr+label%3Aabandoned
4. Please use issue number in a branch name.
5. When you are ready to make a pull request please follow PR guidelines here - https://github.com/checkstyle/checkstyle
6. If you start a PR then please finish it.

### Git commands
1. Prepare branch:

        git checkout origin/master           # Switching to epam's master
        git checkout -b <issue_name>         # Creating new branch for the task
        git pull --rebase upstream/master    # Updating upstream master
        git merge upstream/master            # Merging upstream master into our new branch
