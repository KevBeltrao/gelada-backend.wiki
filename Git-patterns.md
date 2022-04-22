# Commits ✏️ 
## Patterns
- All commits must be "SignOff", so use **"commit -sm"**
- Use **imperative** verbs ("Add feature" instead of "Adding feature" or "Added feature")
- Consider using an **emoji** at the beginning of the commit message

## Example
```bash
git commit -sm "feature(input) ✨ create input component"
```
## Emojis
Emoji | Code | Commit Type
---|---|---
:sparkles: | `:sparkles:` | New feature
:nail_care: |`:nail_care:`| Improve UI/UX
:memo: | `:memo:` | Write documentation
:bug: | `:bug:` | Fix bugs
:fire: | `:fire:` | Fix bugs in production (hotfix)
:white_check_mark: | `:white_check_mark:` | Add tests
:lock: | `:lock: ` | Improve security
:construction: | `:construction:` | Under construction
:rocket: | `:rocket:` | New version
:see_no_evil:| `:see_no_evil:` | Work around (pt-br: "Gambiarra")
:ok_hand: | `:ok_hand:` | Code review changes
:hammer: | `:hammer:` | Refactor code
:boom: | `:boom:` | Conflict merge
:scissors: | `:scissors:` | Legacy code removal
:milky_way: | `:milky_way:` | Add images/icons

# Pull Requests 🆙 
- Pull requests should describe with **details** what have you **done** and how to **test**
- Remember to assign the other members as **reviewers**
- Only merge when your pull request has **at least 2 approvals** 

## Template

```markdown

The PR meets the following points:
- [ ] The commit follows the commit style guide
- [ ] Tests were added

<!-- DESCRIBE WHAT HAVE YOU DONE -->
<!-- DELETE TOPICS YOU WILL NOT USE -->
# What I did
## 🔨 Refactors
- [TASK CARD'S  NUMBER] **Description of what have you done at the code level**
  - :commit_emoji: - [COMMIT MESSAGE](commit link)

## 🐛 Bug fixes
- [TASK CARD'S  NUMBER] **Description of each item at the code level**
  - :commit_emoji: - [COMMIT MESSAGE](commit link)

## 🔥 Hotfixes
- [TASK CARD'S  NUMBER] **Description of each item at the code level**
  - :commit_emoji: - [COMMIT MESSAGE](commit link)

## 📄 Documentation
- [TASK CARD'S  NUMBER] **Description of each item at the code level**
  - :commit_emoji: - [COMMIT MESSAGE](commit link)

## ✨ New features
- [TASK CARD'S  NUMBER] **Description of each item at the code level**
  - :commit_emoji: - [COMMIT MESSAGE](commit link)

<!-- DESCRIBE HOW TO TEST YOUR PR -->
# How to test
1. First step to test
2. Second step to test
3. Third step to test
<!-- ... -->
```
