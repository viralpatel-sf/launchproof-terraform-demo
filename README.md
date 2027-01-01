# LaunchProof Terraform demo

One private S3 bucket, managed with Terraform and protected by [LaunchProof](https://github.com/viralpatel-sf/launchproof-test).

| When | What happens |
|---|---|
| A pull request | Terraform plan and the `aws-apn-id` tag check. A failed check blocks the merge |
| Merge to `main` that changes `infra/` | Tag check, deploy, live tag check and a launch approval request |
| A `/launchproof` comment | The deal owner approves, rejects, corrects or records the revenue share |
| **Actions → LaunchProof → Run workflow** | `setup`, `history` or `report` |

The two files in [.github/workflows](.github/workflows) call LaunchProof's shared workflow, pinned to a commit. Deals are in the Partner Central Sandbox: they are practice data.
