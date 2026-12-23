This repository holds the list of third party contributors who can open pull requests on our public repositories. Pull requests from anyone who isn't vouched for are closed automatically.

## Commands

| Command                    | What it does                                      |
| -------------------------- | ------------------------------------------------- |
| `!vouch`                   | Vouches for the author of the issue or PR         |
| `!vouch @user [reason]`    | Vouches for a specific user                       |
| `!denounce`                | Blocks the author of the issue or PR              |
| `!denounce @user [reason]` | Blocks a specific user                            |
| `!unvouch`                 | Removes the author of the issue or PR             |
| `!unvouch @user`           | Removes a user, whether vouched for or denounced  |

## Format

```text
# comments
username
-denounced-username
-another-username Reason for denouncing
```
