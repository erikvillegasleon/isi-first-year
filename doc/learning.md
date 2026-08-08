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

# Git

## Send Changes to a Repository

In a project, I always have the responsibility of saving every change and giving information about it. To do this, we have the tool Git, which helps us handle these changes and manage them.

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
```

For the description of the change, it is recommended to use keywords to avoid confusing our co-workers.

Finally, the command is:

```bash
git push origin "branch_name"
```
