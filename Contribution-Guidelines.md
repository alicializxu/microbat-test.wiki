Welcome to the microbat-test repository! We appreciate your interest in contributing to our project. Before you get started, please take a moment to read through our contribution guidelines.
# Commit Guidelines
1. **Keep Commits Atomic**: Each commit should represent a single logical change. Avoid bundling unrelated changes in a single commit.
1. **Use Conventional Commits**: The project uses [commitlint](https://github.com/conventional-changelog/commitlint/tree/master/@commitlint/config-conventional) to validate commit messages. Follow the [conventional commits specification](https://www.conventionalcommits.org/en/v1.0.0/) for your commit messages. 
# Issue Guidelines
1. **Keep Issue title standardized**: In order to manage issues more systematically and facilitate future resolution and tracking, please standardize the format of issue title. Issue title should start with `Microbat-(num):`, among them `(num)`is the serial number of the issue. The specific example is as follows: <br>
`Microbat-1234: I have a new bug.`
1. **Suggest using a standardized issue body format**: In order to have a clearer understanding of the issue and resolve it as soon as possible, we suggest that you use a standardized issue template. This way, personnel who solve issues will be able to locate the problem more quickly and accurately. The issue template is as follows:<br>
  ```
  #Details:
    Types:                (bug|improvement|task|new feature...)
    Priority:             (major|minor...)
    Affects Version:   
    Component/s:          (describe the subpart of the issue)
    Labels:

  #Description:
    (Briefly describe what the issue you have encountered is.)
    (Screenshots of codes can be added to help explain your issue.)
    (If the type you propose is not a bug, you only need to complete this part)

  #Stack trace：
    (You can paste your stack trace code here.)

  #Result:
    Desired Output：
    Actual Output：
  ```

# Pull request Guidelines
1. **[delete-branch]keyword**: If the branch created for the pull request is unlikely to be used in the future, you can include a specific keyword `[delete-branch]` in the pull request title. Workflows will validate this keyword after the pull request is merged and delete the branch accordingly.
2. **Issue relation**: If the pull request is related to a certain issue, specify the issue number by including the issue header `Microbat-(num): ` at the beginning of the pull request title.

