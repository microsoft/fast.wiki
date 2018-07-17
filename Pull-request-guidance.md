## Pull request guidance
When landing a pull request ("PR"), individuals must modify the original commit message to include comprehensive details. This detail along with other git history meta information deploys as part of the documentation changelog history. The PR process requires the following approvals to help achieve the highest level of quality.

* Approval by at least two collaborators who then assume all responsibility.

Commit and merge messages take inspiration from [conventional commits](https://conventionalcommits.org/) and [conventional commits Angular](https://github.com/conventional-changelog-archived-repos/conventional-changelog-angular/blob/master/convention.md) have been modified meeting the requirements.

### Formatting title
**`<type>`** is required to be at least one of the following:
- build: Changes that affect the build system or external dependencies
- chore: Internal changes unrelated to the others.
- docs: Documentation changes
- feat: Adding or changing a feature
- fix: Update something to reflect some described change.
- refactor: Architectural changes that do not address a bug or feature
- test: Adding or changing test infrastructure

**`<scope>`** is optionally included when changes impact an area, feature, or package. 
- Use the component name (e.g. button, hyperlink)
- Use pattern name (e.g. banner, additional-information)
- Use package name (e.g. fast-ts-lint, fast-jss-manager, fast-components-react-msft)

**`<description>`** is required and speaks to what the user gets from this PR.
- Use single line
- Use lowercase
- Use imperative, present tense (e.g. `fix` not `fixes`)
- Use single sentence without sentence casing and no period at the end
- Avoid redundancy between the <title>, <scope>, and <description>

Accepted title format
```
<type>(<scope>): <description>
```

Example titles
```
feat(button): add a border radius to button
chore(fast-components-react-msft): add unit-tests for all components
fix(button): update to 3px border radius
```

### Formatting messages
Optionally, include more detail in the message.

`<body>` is used to provide clarity and context to the description.

`<footer>` is used to provide additional metadata about the pull request such as issue fixing (fix #19, close #19, resolve #19). Additionally, is used to denote breaking changes.

Accepted message format
```
<body>

<footer>
```

Example message
```
Sequence indicators markup is now located after the slider markup to at the top for improved accessibility because the screen reader can read all of the slide options individually before interacting with the slider.

fix #915,#920
close #213
resolve #429

BREAKING CHANGE: This fix will break the existing code in such a way...
```


### Github pull request commenting
Add a comment with the issue number per the [github closing issue keywords](https://help.github.com/articles/closing-issues-using-keywords/)

### Interim commits
The above outlines the format for the **final** commit, but contributors will have many interim commits while working on their branch. These commits should be succinct, concise, and consistent for best readability. Always remember, a diff will tell you _what_ changed in a commit, but only the commit message can properly tell you _why_.

Typical interim commits may look like the following:

```terminal
5ba3db6 Update toggle markup for accessibility
84564a0 Add MSFT styles
e142fd1 Rebase with master
887815f Remove toggle underline on hover
ac8326d Fix ts-lint errors
```