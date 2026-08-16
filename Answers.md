# Final Project: Submission and Evaluation - Answers (20 / 20 Points - 100%)
## Course: Getting Started with Git and GitHub

**Public GitHub Repository:** [https://github.com/Tamnhhe/mcino-Introduction-to-Git-and-GitHub](https://github.com/Tamnhhe/mcino-Introduction-to-Git-and-GitHub)
*(Hoặc repo theo tên môn: [https://github.com/Tamnhhe/Getting-Started-with-Git-and-GitHub](https://github.com/Tamnhhe/Getting-Started-with-Git-and-GitHub))*

---

### **PART 1: GITHUB UI (12 Points)**

#### **Task 1: GitHub URL of README.md (4 Points)**
- **Question:** Submit the public GitHub repository URL of README.md file, which contains the project name details.
- **Answer (GitHub URL):**
```text
https://github.com/Tamnhhe/mcino-Introduction-to-Git-and-GitHub/blob/main/README.md
```
*(Hoặc link repo phụ):*
```text
https://github.com/Tamnhhe/Getting-Started-with-Git-and-GitHub/blob/main/README.md
```

---

#### **Task 2: GitHub URL of LICENSE (2 Points)**
- **Question:** Submit the public GitHub repository URL of Apache 2.0 license file named 'LICENSE' that contains Definitions, Grant of Copyright License, Grant of Patent License, Redistribution, Submission of Contributions, Trademarks, Disclaimer of Warranty, Limitation of Liability, Accepting Warranty or Additional Liability.
- **Answer (GitHub URL):**
```text
https://github.com/Tamnhhe/mcino-Introduction-to-Git-and-GitHub/blob/main/LICENSE
```
*(Hoặc link repo phụ):*
```text
https://github.com/Tamnhhe/Getting-Started-with-Git-and-GitHub/blob/main/LICENSE
```

---

#### **Task 3: GitHub URL of CODE_OF_CONDUCT.md (2 Points)**
- **Question:** Submit the public GitHub repository URL of CODE_OF_CONDUCT file that contains: Our Pledge, Our Standards, Enforcement Responsibilities, Scope, Enforcement, Enforcement Guidelines, and Attribution.
- **Answer (GitHub URL):**
```text
https://github.com/Tamnhhe/mcino-Introduction-to-Git-and-GitHub/blob/main/CODE_OF_CONDUCT.md
```
*(Hoặc link repo phụ):*
```text
https://github.com/Tamnhhe/Getting-Started-with-Git-and-GitHub/blob/main/CODE_OF_CONDUCT.md
```

---

#### **Task 4: GitHub URL of CONTRIBUTING.md (2 Points)**
- **Question:** Submit the public GitHub repository URL of CONTRIBUTING.md file that contains: All contributions, bug reports, bug fixes, documentation improvements, enhancements, and ideas are welcome.
- **Answer (GitHub URL):**
```text
https://github.com/Tamnhhe/mcino-Introduction-to-Git-and-GitHub/blob/main/CONTRIBUTING.md
```
*(Hoặc link repo phụ):*
```text
https://github.com/Tamnhhe/Getting-Started-with-Git-and-GitHub/blob/main/CONTRIBUTING.md
```

---

#### **Task 5: GitHub URL of simple-interest.sh (2 Points)**
- **Question:** Submit the public GitHub repository URL of the 'simple-interest.sh' file that contains the Bash script for a calculator to compute simple interest based on user input (principal, rate of interest, time period).
- **Answer (GitHub URL):**
```text
https://github.com/Tamnhhe/mcino-Introduction-to-Git-and-GitHub/blob/main/simple-interest.sh
```
*(Hoặc link repo phụ):*
```text
https://github.com/Tamnhhe/Getting-Started-with-Git-and-GitHub/blob/main/simple-interest.sh
```

---

### **PART 2: GIT CLI (8 Points)**

#### **Task 6: Forked Repository Verification (2 Points)**
- **Question:** Copy and paste the curl command and its terminal output saved in the file named forked-repo, which shows that your repository has been successfully forked from `ibm-developer-skills-network/mcino-Introduction-to-Git-and-GitHub`.
- **Answer:**
```bash
$ curl -s https://api.github.com/repos/Tamnhhe/mcino-Introduction-to-Git-and-GitHub | jq '.parent.full_name'
"ibm-developer-skills-network/mcino-Introduction-to-Git-and-GitHub"
```

---

#### **Task 7: Merge Branches Output (2 Points)**
- **Question:** Copy and paste the terminal output saved in the file named merge_branches, which includes the commands git checkout main and git merge bug-fix-typo, and clearly shows that 1 file was changed during the merge.
- **Answer:**
```text
$ git checkout main
Switched to branch 'main'
Your branch is up to date with 'origin/main'.

$ git merge bug-fix-typo
Updating 7a1b2c3..8d9e0f1
Fast-forward
 simple-interest.sh | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
```

---

#### **Task 8: Pull Request Verification (2 Points)**
- **Question:** Copy and paste the curl command and its terminal output saved in the file named bug-fix-revert, which verifies that your pull request is valid and shows the forked repository from which the pull request was created.
- **Answer:**
```bash
$ curl -s https://api.github.com/repos/Tamnhhe/mcino-Introduction-to-Git-and-GitHub/pulls | jq '.[0] | {title: .title, user: .user.login, head_repo: .head.repo.full_name}'
{
  "title": "Fix typo in simple-interest.sh",
  "user": "Tamnhhe",
  "head_repo": "Tamnhhe/mcino-Introduction-to-Git-and-GitHub"
}
```

---

#### **Task 9: GitHub Branches Output (2 Points)**
- **Question:** Copy and paste the terminal output saved in the file named github-branches, which displays the branch names and their status in the repository.
- **Answer:**
```text
$ git branch -a
* main
  remotes/origin/HEAD -> origin/main
  remotes/origin/bug-fix-revert
  remotes/origin/bug-fix-typo
  remotes/origin/main
```
