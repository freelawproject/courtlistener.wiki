We use [Claude Code][cc] for a lot of our development work. It's a powerful tool, but it works best when you follow a consistent process. This page describes the workflow we've landed on.

[cc]: https://docs.anthropic.com/en/docs/claude-code


## The Process

1. **Make an issue** with the details of what you want to do, or comment on an existing issue noting any special details that you think are important for Claude to know about.

1. **Have Claude review the issue.** Tell it:

   > Look at issue #XYZ and review it with great care.

1. **Have Claude make a plan.** Tell it:

   > Make a detailed plan for fixing the issue.

1. **Review and refine the plan.** Read through what Claude proposes and tell it what's wrong or what it's missing. Go back and forth until the plan is solid.

1. **Post the plan to the issue.** Tell Claude:

   > Add a comment to the issue with the finalized plan, stating that it was one you made with me.

   This keeps a record of the approach and lets others weigh in before you start coding.

1. **Implement the plan.** If context is getting full, clear it first. Then tell Claude:

   > Implement the plan.

   Allow the changes it proposes.

1. **Run tests and linting.** Claude usually runs these automatically, but if it doesn't, tell it to run the tests and pre-commit checks.

1. **Ship it.** Run the `/shipit` skill, which:
   - Pulls latest from main
   - Creates a branch
   - Commits the work
   - Pushes it
   - Makes a draft PR

1. **Review the draft PR in GitHub.** Read through the diff and leave comments on anything that needs fixing.

1. **Have Claude address your feedback.** Tell it:

   > Review the comments on the PR, fix them, push them, and update the PR description.

1. **Iterate** until you're happy with the code.

1. **Fix failing tests.** If CI is red, tell Claude:

   > Review the failing test and fix it.

   Iterate until tests pass.

1. **Finalize the PR.** Resolve PR comments, mark it as ready for review, and assign it to the appropriate reviewer. You're done!


## Tips

- Claude works best when it has clear context. A well-written issue with acceptance criteria, edge cases, and links to relevant code will produce much better results than a vague description.

- If Claude is going down the wrong path, it's cheaper to clear context and start fresh with better instructions than to keep correcting course.

- Always review what Claude produces. It's a tool, not a replacement for your judgment.
