## Git Ground-Rules

### Pull Requests

- **Protected `main` Branch**: The `main` branch is protected and can only be modified through pull requests that require approval from multiple developers. This ensures that changes are reviewed before being integrated.
- **Frequent Merges**: Merge changes into `main` regularly to keep it up to date. This minimizes merge conflicts and ensures that all branches are based on the latest code.
- **Review Process**: Ensure that pull requests are thoroughly reviewed. Look for code quality, adherence to coding standards, and potential bugs.

_This may change if `dev` and/or `test` branches are added._

### Branches

- **Long-Lasting Branches**: The `main` branch is the only persistent branch currently. Direct commits to `main` are prohibited; all changes must go through reviewed pull requests.
- **Additional Branches**: If the project grows, consider adding:
  - `dev` for granular changes that should not go directly into `main` (and the users’ hands).
  - `test` for running automated tests and merging changes automatically at specific intervals.
- **Avoid Excessive Branching**: Limit the creation of temporary branches. Focus on keeping the branch structure simple and clean.
- **Branch Naming Conventions**: Use descriptive names for branches that reflect their purpose. Stick to kebab-case for naming. Examples include:
  - `enhancement/branch-name` for new features.
  - `bug/something-broke` for bug fixes.
- **Branch Cleanup**: Delete branches once they are merged to keep the repository tidy.

### Commits

- **Descriptive Titles**: Each commit should have a short, descriptive title summarizing the changes made. This helps others understand the commit at a glance.
- **Small and Frequent Commits**: Commit often with small, manageable changes. This makes it easier to track changes and identify issues.
- **Commit Messages**: After the short title, add a blank line followed by a more detailed description if necessary. Use this space for additional context, explanations, and Squeak tags like Co-Authors.
- **Atomic Commits**: Ensure each commit represents a single logical change. Avoid mixing unrelated changes in a single commit.

### Additional Guidelines

- **Issue Tracking Integration**: Reference related issue numbers in commit messages and pull requests. This provides context and links changes to specific tasks or bug reports. _This is still a TODO_
- **Rebase and Squash**: When necessary, use rebase and squash to clean up commit history before merging. This helps maintain a clear and concise history in `main`.
- **Code Consistency**: Ensure that code follows consistent styles and conventions throughout the project. Use pre-commit hooks to enforce coding standards. _This is still a TODO_
- **Conflict Resolution**: Resolve merge conflicts promptly. Communicate with team members to understand the changes and ensure that conflicts are resolved correctly.
- **Documentation Updates**: When making significant changes, update relevant documentation. This includes README files, code comments, and any other project documentation. Keep most of the documentation in this wiki. The README should include a short overview of the project including screenshots.