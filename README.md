# 12y26

A test repository for coding with Claude, and a place to learn how Claude and GitHub work together.

## The idea in one minute

**GitHub** stores a project and remembers every change made to it. **Claude** can read the project, make changes, and propose them to you. You decide what gets in.

1. You ask Claude for something in plain words.
2. Claude makes the change on a separate copy, called a branch.
3. Claude opens a pull request, which shows you exactly what would change.
4. You review it, ask for adjustments if needed, and merge it when you are happy.

Until you merge, the main version of the project stays as it was.

## Words you will see

| Word | What it means |
| --- | --- |
| Repository (repo) | A project folder on GitHub, including its full history |
| README | The file GitHub shows on a repository's front page. You are reading one |
| Commit | A saved change with a short message saying what it does |
| Branch | A separate line of work, so changes don't affect the main version |
| `main` | The branch that holds the accepted version of the project |
| Pull request (PR) | A proposal to bring a branch's changes into `main` |
| Diff | The before-and-after view of a change. Green lines are added, red lines are removed |
| Merge | Accepting a pull request, so its changes become part of `main` |
| Issue | A note on GitHub about a bug, an idea or a task |

## How to review and merge a pull request

1. Open the repository on GitHub and select the **Pull requests** tab.
2. Open the pull request and read its description.
3. Look at the changed files to see the diff.
4. If something is wrong or unclear, tell Claude what to change. The same pull request will be updated.
5. When you are happy, select **Merge pull request** and confirm.

If you don't want the change, close the pull request instead. Nothing in `main` changes.

## How to ask Claude for good results

Say what you want, why you want it, and how you will know it is right.

| Vague | Clearer |
| --- | --- |
| "Make a website" | "Make a one-page website that lists my five favourite books, with a title and a short note for each" |
| "Fix it" | "The button does nothing when I click it. Find out why, fix it, and tell me how you tested it" |
| "Improve the README" | "Add a section to the README explaining how to open the website on my computer" |

A few habits that help:

- **Start small.** One change per request is easier to review.
- **Ask questions.** "Explain this file to me as a beginner" is a perfectly good request.
- **Check the result.** Claude can make mistakes, so read the diff and try the change yourself.
- **Keep secrets out.** Never put passwords or access keys in a repository, especially a public one like this.

## Practice exercises

Tick these off as you go by asking Claude to change `[ ]` to `[x]`.

- [ ] Review and merge a pull request.
- [ ] Ask Claude to add one sentence about a hobby to this README, then review the diff.
- [ ] Ask for a change to a pull request before you merge it.
- [ ] Edit this file yourself on GitHub, using the pencil icon, and commit the change.
- [ ] Create an issue describing a small idea, then ask Claude to work on it.
- [ ] Ask Claude to build a simple one-page website in this repository.

## Learn more

- [GitHub's Hello World tutorial](https://docs.github.com/en/get-started/using-github/hello-world)
- [GitHub's pull request quickstart](https://docs.github.com/en/pull-requests/get-started/pull-request-quickstart)
- [Using Claude Code in the cloud](https://code.claude.com/docs/en/claude-code-on-the-web)
- [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices)
