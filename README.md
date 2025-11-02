# Feedback Form

A simple repository for collecting user feedback, bug reports, and feature requests using **GitHub Issue Forms**.

---

## 🚀 Quick — How to Submit Feedback

1. Go to the **Issues** tab of this repository: `https://github.com/<your-username>/<your-repo>/issues`  
2. Click **New issue**.  
3. Select the **Feedback** template.  
4. Fill the form and submit — each submission becomes a GitHub Issue.

> Tip: If you don't see a Feedback template, check the **Issue templates** under `.github/ISSUE_TEMPLATE` or contact the repo maintainer.

---

## ✍️ What to include in feedback

- **Short summary:** One-line title of the problem or idea.  
- **Details:** Steps to reproduce, expected vs. actual behavior, browser/OS if relevant.  
- **Category:** Bug / Suggestion / Other.  
- **Contact (optional):** Email if you'd like a reply.

---

## 🔐 Privacy note

This repository is **public** (unless you changed it). Issues and their content are visible to anyone.  
**Do not** include passwords, tokens, or other sensitive personal data in feedback.

---

## 🛠 For repo maintainers — add or edit the Issue Form

To use the built-in form UI, create a YAML file:  
`.github/ISSUE_TEMPLATE/feedback.yml`

Here is a minimal example you can paste into that file:

```yaml
name: Feedback
description: Submit feedback, bug reports, or feature requests
title: "[Feedback] {{title}}"
labels: [feedback]
body:
  - type: input
    id: title
    attributes:
      label: Short summary
      description: One-line summary of your feedback
      placeholder: "App crashed when clicking Save"
      required: true
  - type: textarea
    id: details
    attributes:
      label: Details
      description: Describe the issue or suggestion in detail (steps to reproduce, expected vs actual).
      placeholder: "Steps to reproduce..."
      required: true
  - type: dropdown
    id: category
    attributes:
      label: Category
      options:
        - Bug
        - Suggestion
        - Other
      required: true
  - type: input
    id: contact
    attributes:
      label: Email (optional)
      placeholder: "you@example.com"
      description: If you'd like a response, leave your email.


