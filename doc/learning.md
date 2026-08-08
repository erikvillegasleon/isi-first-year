# Learning Notes

## 2026-08-08 -- Django App

A Django app is a functional module of a website.

It is a Python package that groups together all the code needed for a specific task, such as managing users, products, a blog, or payments.

A Django project can contain multiple apps. For example, an academic platform could have apps for subjects, users, and study resources.

## Creating an App

To create a new Django app, run this command from the folder that contains `manage.py`.

```bash
python manage.py startapp app_name
```

Example:

```bash
python manage.py startapp subjects
```

The `subjects` app will manage academic subjects, units, and study resources.

# 2026-08-08 - Git

## Send Changes to a Repository

In a project, I am responsible for saving changes and describing them clearly. To do this, we have the tool Git, which helps us handle these changes and manage them.

The command to add an edited document is:

```bash
git add "document_name.extension"
```

To add all edited documents:

```bash
git add .
```

After that command:

```bash
git commit -m "description of the change"

git commit -m "docs: add project structure notes"
git commit -m "feat: add subjects app"
git commit -m "fix: correct subject model"


```

For commit messages, it is recommended to use clear and descriptive keywords to avoid confusing collaborators.

Finally, the command is:

```bash
git push origin "branch_name"
```




## Change the Repository Name 

To change the repository name, I went to the repository settings on GitHub.

Then, I changed the repository name and clicked the **Rename** button.

After changing the name on GitHub, I needed to update the remote URL in my local repository.

```bash
git remote set-url origin https://github.com/your-username/your-new-repository-name.git
```

The `origin` remote represents the connection between my local repository and GitHub.

This command updates the remote URL after the repository name changes.