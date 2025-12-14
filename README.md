# GitHub-Issues-Tutorial
Learning how to use GitHub Issues for issue tracking and management

## What are GitHub Issues?

GitHub Issues are a powerful tool for tracking bugs, feature requests, tasks, and other project-related items. They help teams organize and prioritize work, discuss implementation details, and maintain a history of decisions.

## How to Create an Issue

1. Navigate to your repository on GitHub
2. Click on the "Issues" tab
3. Click the "New issue" button
4. Add a descriptive title and detailed description
5. Optionally assign labels, assignees, and milestones
6. Click "Submit new issue"

## Referencing Issues in Commits

You can reference an issue in a commit message by including the issue number with a hash symbol:
- Example: `Updated documentation, see #1`
- This creates a link from the commit to the issue

## Automatically Closing Issues

GitHub can automatically close issues when you use specific keywords in commit messages:
- `fixes #1` or `closes #1` or `resolves #1`
- When the commit is merged into the default branch, the issue will be automatically closed
- This is especially useful for tracking when bugs are fixed or features are completed
