# Client Reviews Publishing Guide

## Reviewer submission

1. A client opens the **Submit a Review on GitHub** link from a proposal or the portfolio.
2. The client selects one project category, writes feedback, and checks the publication-permission statement.
3. GitHub Actions adds the matching category label and `review:pending`, then posts the existing thank-you response.
4. A submitted review is not public on the portfolio at this stage. The GitHub Issue itself is public.

## Manual approval and publication

Before publication, review the Issue and confirm that the feedback is appropriate and that the publication-permission checkbox is checked.

Add the `review:approved` label to the Issue. The GitHub Actions workflow then writes the approved review into `data/client-reviews.json`. The matching portfolio page reads only its own category:

- `review:aws-asg` → AWS EC2 Auto Scaling Group proposal
- `review:kubernetes-eks` → Kubernetes & Amazon EKS proposal
- `review:other` → Portfolio page, Other Projects section

The category is determined from the submitted form, not from the approval label. The workflow rejects publication if the category, feedback, or permission is missing.

## Removing a published review

Remove the `review:approved` label from the Issue. The workflow removes that Issue's entry from `data/client-reviews.json`, so it is no longer displayed on the portfolio.

## Important

- Never add `review:approved` before checking the review and publication permission.
- Do not rewrite client feedback as if it were a direct quotation. If editing is needed, ask the reviewer to submit an updated version.
- The public portfolio displays the reviewer's GitHub username and links to the original Issue.
- The automated thank-you reply is separate from the publication approval process.
- GitHub Actions requires the repository workflow token to have the configured `issues: write` and `contents: write` permissions.
