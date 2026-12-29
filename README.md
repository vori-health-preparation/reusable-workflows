# reusable-workflows

## Terraform Reusable Workflow

[Terraform Reusable Workflow](.github/workflows/terraform.yml) is implemented as:

- Restrict caller to one per repository using `terraform-${github.repository}` as concurrency group to avoid acquiring lock problems
- Basic inputs are validated but not agressively before the actual CI/CD begins
- Checkov scans terraform directory before plan and apply and uploads result on GitHub CodeQL
- Plan happens but only uploaded when plan has something to update AND if the workflow is triggered by `pull_request` or `push` on apply branch (generally `main` or `master`)
- Apply on provided environment (which is assumed to be gated if it is production) for `push` on apply branch
- Asks for different AWS IAM Role (to assume after OIDC claims) for plan and apply because for plan needs read role is enough

> [!NOTE]
> It Assumes each environment should be inside `envs/<environment>` directory optionally terraform parent directory can exist which defaults to `terraform`, so your code should be inside:
> ```
> terraform/envs/<environment>
> ```
> If your code is in `envs/<environment>` directory but inside other directory and not `terraform`, provide that directory name as input `terraform-dir`.
