# Release Notes Generator

An automated tool for generating user-friendly release notes from git commits.

## Purpose

This tool transforms technical git commit messages into polished, user-friendly release notes that communicate value to customers. It saves product teams hours of manual work while ensuring consistent, professional release communications.

## Main Features

- **Smart Commit Parsing**: Automatically categorizes commits into features, fixes, improvements, and breaking changes
- **Conventional Commits Support**: Works seamlessly with Conventional Commits specification
- **Template Engine**: Customizable templates for different audiences (users, developers, executives)
- **AI Enhancement**: Optional AI-powered rewriting for better clarity and user focus
- **Multi-Format Output**: Generate Markdown, HTML, PDF, and plain text formats
- **Changelog Management**: Maintain CHANGELOG.md automatically with semantic versioning
- **Integration Ready**: Works with GitHub Releases, GitLab, Jira, and Slack
- **Version Comparison**: Highlight differences between any two versions

## Sample Usage

```bash
# Install the CLI tool
npm install -g release-notes-generator

# Generate release notes for latest version
release-notes generate \
  --from v1.2.0 \
  --to v1.3.0 \
  --template user-facing \
  --output RELEASE_NOTES.md

# Output:
# ## 🚀 New Features
# - Dark mode support for better nighttime experience
# - Export data to CSV format
# 
# ## 🐛 Bug Fixes
# - Fixed login timeout issue
# - Resolved pagination error on reports page
# 
# ## ⚡ Improvements
# - 40% faster dashboard loading
# - Enhanced mobile responsiveness
```

```python
# Use as a library in your release pipeline
from release_notes import ReleaseNotesGenerator

gen = ReleaseNotesGenerator(
    repo_path='.',
    from_tag='v1.2.0',
    to_tag='v1.3.0'
)

# Generate notes with AI enhancement
notes = gen.generate(
    template='user-facing',
    enhance_with_ai=True,
    target_audience='end-users'
)

# Publish to GitHub Releases
gen.publish_to_github(
    notes=notes,
    prerelease=False
)

# Send notification to Slack
gen.notify_slack(
    webhook_url='https://hooks.slack.com/...',
    channel='#product-updates'
)
```

## Configuration

Create a `.releasenotes.yml` file in your repository:

```yaml
template: user-facing
categories:
  - title: "🚀 New Features"
    labels: ["feat", "feature"]
  - title: "🐛 Bug Fixes"
    labels: ["fix", "bugfix"]
  - title: "⚡ Improvements"
    labels: ["perf", "refactor"]
  - title: "⚠️ Breaking Changes"
    labels: ["breaking"]

exclude:
  - "chore"
  - "docs"
  - "test"

ai_enhancement:
  enabled: true
  provider: "openai"
  focus: "user value"
```

## Quick Start

1. Install: `npm install -g release-notes-generator` or `pip install release-notes-generator`
2. Navigate to your git repository
3. Run: `release-notes init` to create configuration
4. Generate notes: `release-notes generate --from v1.0.0 --to v1.1.0`
5. Review and publish

## Benefits for Product Management

- **Time Savings**: Automate release note creation, save 2-3 hours per release
- **Consistency**: Maintain professional communication standards
- **Customer Focus**: Translate technical changes into user benefits
- **Transparency**: Keep stakeholders informed automatically
- **Compliance**: Maintain accurate change documentation for audits
