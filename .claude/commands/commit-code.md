Review the files that have changed in git, and create a commit with a commit message summarizing the changes made. Always try to give short and concise messages that convey the business logic.

When the user types `/commit-code`:
1. Run `git status` to see what files have changed
2. Run `git diff` to see the actual changes
3. Review the changes and create a meaningful commit message
4. Stage the changes with `git add`
5. Commit with the generated message using `git commit -m`
