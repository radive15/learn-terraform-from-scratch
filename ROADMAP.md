# Roadmap — Learning Terraform

## Phase 1 — Foundations
> Get a single VPC running, then turn it into something reusable

- [ ] Stage 1 — AWS Budgets alert (manual), then initial VPC setup
  - [ ] AWS Budgets alert created manually in the AWS Console (safety net first, not managed by Terraform)
  - [ ] VPC in `vpc/`: provider with `default_tags`, `aws_vpc`, DNS settings
  - [ ] Input variables (`region`, `vpc_cidr`)
  - [ ] Outputs
  - [ ] First `apply` + `destroy` of the VPC
- [ ] Stage 2 — Move VPC resource into a reusable module (`moved` block for zero-downtime state migration)
  - [ ] Re-apply the VPC so the state has something to migrate
  - [ ] Reusable module in `modules/vpc/` (`required_providers` only, no `provider` block)
  - [ ] Root `vpc/` calls the module; outputs read from `module.vpc.*`
  - [ ] Plan without `moved` → 1 to add, 1 to destroy (the problem)
  - [ ] `moved` block → 0 to add, 0 to change, 0 to destroy (same VPC ID, state address updated)
- [ ] Stage 3 — Multi-environment folder structure (`environments/dev` + `environments/prod`, separate state per folder, committed `terraform.tfvars`)
  - [ ] Module input `name` replaces the hardcoded `Name` tag (no default — fail fast if a caller forgets it)
  - [ ] `environments/dev` calls the module; values live in `terraform.tfvars`, declarations in `variables.tf`
  - [ ] Plan in dev → 1 to add, `Name = "learn-terraform-dev"`
  - [ ] `environments/prod` with a non-overlapping CIDR (`10.1.0.0/16`) — ready for future peering/Transit Gateway
  - [ ] Remove the old `vpc/` folder (after `terraform state list` was empty — no orphaned VPC)
  - [ ] Apply + destroy dev; prod had no state file and still planned 1 to add (isolation proven)
- [ ] Stage 4 — Remote state with S3 backend (native locking via `use_lockfile`, no DynamoDB table)
  - [ ] State bucket + versioning in a separate `bootstrap/` folder with its own local state (dependency order inferred from the `aws_s3_bucket.tfstate.id` reference)
  - [ ] Explicit public access block (all 4 settings `true`, verified with `aws s3api get-public-access-block`)
  - [ ] `backend "s3"` with `use_lockfile` in `environments/dev` — `init -migrate-state` (not `-reconfigure`), same VPC ID, plan → no changes
  - [ ] `backend "s3"` in `environments/prod` — same bucket, different `key` (`prod/terraform.tfstate`); plain `init`, since prod has no state to migrate yet
  - [ ] Lock lifecycle visible via `aws s3api list-object-versions` (each run leaves a `.tflock` version + delete marker because of bucket versioning)

## Phase 2 — Networking
> Public/private subnets and real routing

- [ ] Stage 5 — Data sources (account ID, region, AZs)
- [ ] Stage 6 — Locals and public/private subnets with `for_each`
  - [ ] Subnet map in `locals`, keyed by AZ
  - [ ] Public and private subnets created with `for_each` (state address uses the key: `aws_subnet.private["<az>"]`)
  - [ ] Compare with `count`: remove the first item from the list and read the plan → indexes shift, other subnets get replaced (the problem `for_each` solves)
- [ ] Stage 7 — Internet Gateway & public route table
- [ ] Stage 8 — NAT Gateway & private route table (conditional per environment)
  - [ ] `count` as an on/off switch (`count = var.enable_nat ? 1 : 0`) — the case where `count` is the right choice
  - [ ] Zonal NAT: single NAT in dev, one per AZ in prod with `for_each`
  - [ ] Regional NAT (`availability_mode = "regional"`, needs `vpc_id`, no `subnet_id`) as the alternative to one NAT per AZ
  - [ ] Write down the trade-off (cost, availability, simplicity) and pick one for prod
- [ ] Stage 9 — VPC Flow Logs (CloudWatch Logs + IAM Role)
- [ ] Stage 10 — VPC Endpoints (S3 Gateway + Interface)

## Phase 3 — Production-Grade Practices
> Validation, tagging, and safeguards a real team would require

- [ ] Stage 11 — Variable validation, `deprecated` inputs/outputs & full outputs
  - [ ] Use `deprecated` only inside `modules/vpc/` — on a root module output it is an error
- [ ] Stage 12 — Tagging strategy (required tags, naming convention)
- [ ] Stage 13 — Lifecycle & production safeguards (`prevent_destroy`, `destroy = false`)
- [ ] Stage 14 — Cross-stack references within the same environment (dev and prod never read each other's state)
  - [ ] Small `app/dev` stack with its own state: one security group inside the dev VPC
  - [ ] Read `vpc_id` from the dev network outputs with `terraform_remote_state`
  - [ ] Know the trade-off: the reader needs access to the whole state file — SSM Parameter Store or data sources are the looser alternatives
- [ ] Stage 15 — `check` blocks for post-plan/apply invariants
- [ ] Stage 16 — Ephemeral resources & write-only arguments (standalone lab: ephemeral `random_password` → `aws_ssm_parameter` `value_wo`, since the VPC has no secrets)

## Phase 4 — Advanced HCL
> Language features for handling variation cleanly

- [ ] Stage 17 — Dynamic blocks
- [ ] Stage 18 — Explicit `depends_on` review
- [ ] Stage 19 — Declarative `import`, `moved` & `removed` blocks, plus `terraform query` to discover existing resources

## Phase 5 — Testing & CI/CD
> Prove it works automatically, every time

- [ ] Stage 20 — Native testing with `terraform test` (`.tftest.hcl`)
- [ ] Stage 21 — Tooling, run locally first (`tflint`, `trivy`, `terraform-docs`)
  - [ ] Check `trivy --version` first: never use 0.69.4–0.69.6 (March 2026 supply chain attack)
- [ ] Stage 22 — CI pipeline (GitHub Actions + OIDC to AWS, third-party actions pinned to commit SHA)
  - [ ] Pin the Trivy version too, not only the action SHA — the action downloads the Trivy binary separately
  - [ ] Checks on every PR: `fmt -check`, `validate`, `tflint`, `trivy`, `terraform test`
  - [ ] `terraform plan` on every PR, using a read-only IAM role
- [ ] Stage 23 — Apply flow in CI
  - [ ] Separate IAM role for apply; its trust policy only accepts the protected GitHub environment
  - [ ] Merge to `main` → apply dev
  - [ ] Prod apply waits for manual approval (GitHub environment with required reviewers)
  - [ ] Apply the saved plan file, so what was reviewed is what gets applied
- [ ] Stage 24 — Module versioning
  - [ ] Tag the VPC module `v1.0.0` and pin it in the caller (`?ref=v1.0.0`)
  - [ ] Release `v1.1.0`: upgrade dev first, prod stays on `v1.0.0` until dev is proven
- [ ] Stage 25 — Drift detection, state recovery & final README
  - [ ] Change a tag by hand in the AWS Console → `terraform plan -detailed-exitcode` returns exit code 2
  - [ ] Scheduled plan in CI that alerts on drift (test it while the infra is up — after a `destroy`, every plan shows changes)
  - [ ] State recovery drill in dev: back up the state, break it, restore an older S3 object version, plan → no changes
  - [ ] Final README

## Bonus (optional)

- [ ] Integration testing with Terratest (Go)

### Production-level tooling to explore later (not scheduled yet)

- [ ] Cost estimation in CI with Infracost
- [ ] Policy-as-code with Checkov + OPA/Conftest
- [ ] Terragrunt for DRY multi-environment config

## Conventions

- Never commit `.tfstate` files, or `*.tfvars` other than `terraform.tfvars` (non-secret values only) — already covered by `.gitignore`
- Set `required_version = "~> 1.16"` in `terraform {}` — `deprecated` (1.15) and `terraform query` (1.14) fail on older versions
- Always commit `.terraform.lock.hcl` — pins provider versions and checksums so local and CI stay identical
- Create an AWS Budgets alert manually in each AWS account before running anything here (not managed by Terraform) — a forgotten `destroy` should trigger an email, not a surprise bill
- Always run `terraform plan` before `apply` — never apply blind
- **Always run `terraform destroy` when done for the day** — NAT Gateway and VPC Endpoints cost money even when idle
