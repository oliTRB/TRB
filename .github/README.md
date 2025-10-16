# GitHub Actions & Dependabot Configuration

This directory contains the GitHub Actions workflows and Dependabot configuration for automated dependency management and testing.

## 🤖 Dependabot Auto-Merge

The `dependabot-auto-merge.yml` workflow automatically merges Dependabot pull requests when certain conditions are met:

### Auto-Merge Conditions

✅ **Automatically merged:**
- Patch updates (e.g., 1.0.1 → 1.0.2)
- Minor updates (e.g., 1.0.0 → 1.1.0)
- All tests are passing
- No required status checks are failing

⚠️ **Requires manual review:**
- Major updates (e.g., 1.0.0 → 2.0.0)
- Failed tests
- Security vulnerabilities

### Features

- **Smart merging**: Only merges safe updates automatically
- **Test validation**: Waits for all tests to pass before merging
- **Labeling**: Automatically adds appropriate labels to PRs
- **Comments**: Provides clear feedback on PR status
- **Security**: Uses squash merge to maintain clean history

## 🔧 Configuration

### Customizing Test Requirements

Edit the `dependabot-auto-merge.yml` file to match your test setup:

```yaml
- name: Wait for status checks
  uses: lewagon/wait-on-check-action@v1.3.3
  with:
    check-name: 'tests' # Change this to match your test job name
```

### Adjusting Auto-Merge Rules

You can modify which updates get auto-merged by editing the conditions:

```yaml
# Current: Auto-merge patch and minor updates
(steps.metadata.outputs.update-type == 'version-update:semver-patch' || 
 steps.metadata.outputs.update-type == 'version-update:semver-minor')

# Example: Only auto-merge patch updates
steps.metadata.outputs.update-type == 'version-update:semver-patch'
```

## 📋 Dependabot Configuration

The `dependabot.yml` file configures automatic dependency updates for:

- **npm packages** (Node.js/React Native dependencies)
- **GitHub Actions** (workflow dependencies)
- **Docker images** (if using containers)
- **Python packages** (if using pip)

### Schedule

- Updates run weekly on Mondays at 9:00 AM
- Maximum 10 open PRs for npm dependencies
- Maximum 5 open PRs for other ecosystems

### Customization

Remove unused package ecosystems from `dependabot.yml`:

```yaml
# Remove this section if not using Python
- package-ecosystem: "pip"
  directory: "/"
  # ... rest of config
```

## 🧪 Test Workflow

The `tests.yml` workflow runs on:
- Push to `main` or `develop` branches
- Pull requests to `main` or `develop` branches

### Test Matrix

- Node.js versions: 18.x, 20.x
- Includes linting, testing, and building
- Special Expo/React Native checks
- Security auditing

### Customizing Tests

Update the test workflow to match your project:

```yaml
# For a Python project
- name: Set up Python
  uses: actions/setup-python@v4
  with:
    python-version: '3.9'

- name: Install dependencies
  run: pip install -r requirements.txt

- name: Run tests
  run: pytest
```

## 🔒 Security

### Permissions

The auto-merge workflow uses minimal required permissions:
- `contents: write` - To merge PRs
- `pull-requests: write` - To comment and label PRs
- `checks: read` - To read test status

### Token Usage

Uses `GITHUB_TOKEN` (automatically provided by GitHub) - no additional secrets required.

## 🚀 Getting Started

1. **Enable Dependabot**: The configuration will automatically activate when merged to main
2. **Customize tests**: Update `tests.yml` to match your project's testing setup
3. **Adjust auto-merge rules**: Modify conditions in `dependabot-auto-merge.yml` if needed
4. **Set up branch protection**: Consider requiring status checks on your main branch

### Branch Protection (Recommended)

Go to Settings → Branches → Add rule for `main`:
- ✅ Require status checks to pass before merging
- ✅ Require branches to be up to date before merging
- ✅ Include administrators

## 📊 Monitoring

Monitor the auto-merge workflow:
- Check the Actions tab for workflow runs
- Review Dependabot PRs in the Pull Requests tab
- Watch for security alerts in the Security tab

## 🛠️ Troubleshooting

### Common Issues

**Auto-merge not working:**
- Check if tests are passing
- Verify the `check-name` matches your test job
- Ensure branch protection rules allow auto-merge

**Too many Dependabot PRs:**
- Reduce `open-pull-requests-limit` in `dependabot.yml`
- Consider grouping updates

**Tests failing on Dependabot PRs:**
- Check if dependencies are compatible
- Review test logs in the Actions tab
- Consider updating test configurations

### Getting Help

- Check GitHub Actions documentation
- Review Dependabot documentation
- Open an issue in this repository