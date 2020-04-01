# Our commit convention
Every commits must have his openend issue !

[Let's see this documentation](https://github.com/Digiox/my-contribution/wiki/Issues-conventions) to learn more about our Issues conventions !

Our commit convention is based on a french tutorial from [this blog](https://blog.stack-labs.com/code/devops_conventional_changelog/)

**All our commit must respect this pattern as best as possible:**

```
<type>(<scope>): <subject>
<body>
<footer>
```
The `<body>` and the `<footer`> fields are not required, but `<type>`, `<scope>` and `<subject>`, always need to be present.

Exemple of a good commit:

```
feat(users): add user management page

In order to add users into the system, a managment page has been added. 
The route and services are integrated into the UserModule. 
A mock has been added due to back-end limitation. 

Closes #456 and PRJ-345
```

### What is the `<type`> field ?
The type field is used to specify which "type" of commit it is.

**There is _8_ types of commit:**

* **feat:** To add a feature
* **fix:** When a fix has been made
* **perf:** performance increasing
* **doc:** addition of documentation
* **style:** code linting
* **refactor:** code modification, project structuring and splitting modifications
* **test:** unit test addition
* **chore:** dependencies updates, continuous integration configuration

### What is the `<scope>` field ?
The scope field is used to specify on which element we interacted, it can be a file name, a folder name, or something like a section of the project like **"Homepage" or "Redux**".

### What is the `<subject>` field ?
The subject field is the title of your commit, it is a short description of the commit

### What is the `<body>` field ?
The body field is the description of your commit, it is going to be the detailed explanation or some instructions relative to your commit

### What is the `<footer>` field ?
The footer field is used to link other commits or in the most cases, an issue.
You can specify some keywords to close the linked issue, [see the github documentation](https://help.github.com/en/enterprise/2.16/user/github/managing-your-work-on-github/closing-issues-using-keywords).

When do i need to just linke (without closing) an issue ?
Sometimes, to achieve a work, you have to wait another issue to be resolved.
You have two choices, you can claim the issue, **or just link it like below:**

`waiting for #23`