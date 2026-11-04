Now create working GitHub Actions workflows.

Create two automated workflows:

1. Daily Founder Report:
   - Runs Monday to Friday.
   - Checks overdue follow-ups.
   - Identifies tasks due within three days.
   - Generates a daily priority report.
   - Saves the report in the reports folder.

2. Weekly Founder Summary:
   - Runs every Friday.
   - Summarizes completed tasks.
   - Lists outstanding tasks.
   - Identifies overdue items.
   - Lists upcoming meetings.
   - Identifies pending approvals.
   - Suggests operational improvements.

Allow manual execution using workflow_dispatch.

Use UTC scheduling and document the equivalent Kenya time.

Ensure the workflows run successfully using sample data without external API keys.

Add error handling and automated tests.