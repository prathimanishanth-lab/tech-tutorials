# CI/CD Fundamentals

**Technical Interview Preparation | Tutorial 04**  
**Level:** Beginner to Advanced  
**Focus:** Git, GitHub Actions, GitLab CI/CD, SQL Server, SSIS, ETL and Data Warehousing

## 1. What is CI/CD?

CI/CD stands for **Continuous Integration** and **Continuous Delivery / Continuous Deployment**. It automates integration, validation, testing and release processes.

### Data warehouse example

A developer changes a SQL stored procedure. A controlled workflow may be:

```text
Feature branch -> Pull request -> Build and tests -> Review
    -> Merge to main -> Deploy DEV -> Test -> Deploy UAT
    -> Approval -> Deploy PROD -> Verify
```

Git merging source code does not itself change a production database.

**Interview answer:** CI/CD automates integration, validation, testing and release activities to improve consistency, traceability and delivery speed.

## 2. Continuous Integration (CI)

Developers frequently integrate changes into a shared repository. A push or pull request can trigger builds and tests. Failed checks can block merges when required by branch rules.

```text
Push -> Pipeline trigger -> Validate -> Build -> Test -> Pass / Fail
```

**Interview answer:** CI means integrating changes frequently and validating them through automated builds and tests.

## 3. Continuous Delivery vs Continuous Deployment

| Continuous Delivery | Continuous Deployment |
|---|---|
| Tested changes are ready for release | Qualifying changes release automatically |
| Production release can require manual approval | No routine manual production approval |
| Useful for controlled database releases | Useful for mature automated release systems |

For production SQL Server systems, approval-gated Continuous Delivery is often a sensible approach.

## 4. Pipeline stages

| Stage | Purpose |
|---|---|
| Source | Retrieve code from Git |
| Validate | Check syntax, configuration or project structure |
| Build | Compile/package a project |
| Test | Run automated checks |
| Package | Produce deployment artifacts |
| Deploy DEV | Release to development |
| Deploy UAT | Release to test environment |
| Approval | Authorize production change |
| Deploy PROD | Apply approved artifact |
| Verify | Check success and monitor |

Not all pipelines require every stage.

## 5. Popular tools

- **GitHub Actions:** GitHub-integrated automation.
- **GitLab CI/CD:** GitLab-integrated automation.
- **Azure DevOps Pipelines:** Microsoft build and release platform.
- **Jenkins:** Extensible automation server.
- **TeamCity:** Build and release automation.

## 6. YAML fundamentals

YAML is a human-readable configuration format. GitHub Actions example:

```yaml
name: My First Pipeline
on:
  push:
    branches:
      - main
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Display Message
        run: echo "Pipeline started"
```

| Key | Meaning |
|---|---|
| `name` | Workflow name |
| `on` | Trigger events |
| `jobs` | Groups of work |
| `runs-on` | Execution environment |
| `steps` | Actions or shell commands |
| `run` | Execute a command |

GitLab CI/CD has different YAML syntax.

## 7. Hands-on: First GitHub Actions pipeline

1. Open your `Technical-Interview-Preparation` repository.
2. Choose **Add file > Create new file**.
3. Name the file `.github/workflows/first-pipeline.yml`.
4. Paste the following:

```yaml
name: First CI Pipeline
on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4
      - name: Display Message
        run: echo "Starting CI Pipeline"
      - name: Validate Repository
        run: |
          echo "Checking repository files"
          ls -la
      - name: Pipeline Completed
        run: echo "CI Pipeline Completed"
```

5. Commit with message `Add first GitHub Actions pipeline`.
6. Open **Actions**, select the workflow run and inspect job logs.

**Scope:** This introductory pipeline lists files and prints messages. It does not actually validate SQL, run tests or deploy software.

## 8. SQL Server CI pipeline example

A database project might contain:

```text
DatabaseProject/
  Tables/Customer.sql
  Tables/Sales.sql
  StoredProcedures/usp_LoadCustomer.sql
  StoredProcedures/usp_LoadSales.sql
  DatabaseProject.sqlproj
```

Illustrative GitHub Actions workflow:

```yaml
name: SQL Server CI
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
jobs:
  build:
    runs-on: windows-latest
    steps:
      - name: Checkout Code
        uses: actions/checkout@v4
      - name: Setup MSBuild
        uses: microsoft/setup-msbuild@v2
      - name: Build Database Project
        run: msbuild DatabaseProject/DatabaseProject.sqlproj /p:Configuration=Release
```

**Prerequisites:** A compatible SQL database project and the required build tooling/components must be installed on the runner. Traditional SSDT projects may need additional Visual Studio components; SDK-style SQL projects may use a different build command. A successful build does not prove stored procedures work against a live database.

**Interview answer:** Store schema objects in Git, build and test the database project, produce a DACPAC, and deploy the approved artifact through controlled environments.

## 9. What is a DACPAC?

A `.dacpac` is a SQL Server database schema deployment artifact. It can be produced by a database project build and published with SqlPackage.

Illustrative PowerShell:

```powershell
SqlPackage /Action:Publish `
  /SourceFile:"DataWarehouse.dacpac" `
  /TargetConnectionString:"<SQL_CONNECTION_STRING>"
```

Install SqlPackage and supply credentials securely. **Never publish a DACPAC blindly to production:** review deployment plans, data-loss risks, permissions, and rollback/recovery procedures first.

## 10. SSIS CI/CD and ISPAC

An SSIS deployment workflow can be:

```text
SSIS source -> Build project -> ISPAC -> Deploy DEV SSISDB
    -> Package tests -> Deploy UAT -> Approval -> Deploy PROD
```

An `.ispac` is an SSIS project deployment artifact. It is different from a DACPAC, which describes database schema.

| DACPAC | ISPAC |
|---|---|
| Database schema artifact | SSIS project artifact |
| Typically published with SqlPackage | Typically deployed to SSISDB with SSIS deployment tooling |

Illustrative PowerShell deployment pattern:

```powershell
& "C:\Program Files (x86)\Microsoft SQL Server\160\DTS\Binn\ISDeploymentWizard.exe" `
  /Silent `
  /ModelType:Project `
  /SourcePath:"C:\Build\DW_ETL_Project.ispac" `
  /DestinationServer:"SQLSERVER01" `
  /DestinationPath:"/SSISDB/DW/Projects/DW_ETL_Project"
```

Verify the installed SQL Server/SSIS version, executable path, deployment destination syntax, access rights and SSISDB configuration before using this pattern. SSIS builds may require SSDT and SSIS components on a compatible Windows runner.

## 11. GitLab CI/CD example

GitLab commonly reads `.gitlab-ci.yml`:

```yaml
stages:
  - validate
  - test
  - deploy
validate_job:
  stage: validate
  script:
    - echo "Validating SQL scripts"
test_job:
  stage: test
  script:
    - echo "Running automated tests"
deploy_job:
  stage: deploy
  script:
    - echo "Deployment stage"
  when: manual
```

These are placeholder commands, not actual SQL validation, tests or deployment. A compatible GitLab Runner is required.

## 12. Security and release best practices

- Never hard-code passwords or tokens in YAML.
- Use GitHub Secrets, GitLab CI/CD Variables or a secret manager such as Azure Key Vault.
- Apply least-privilege service identities.
- Keep DEV, UAT and PROD credentials separate.
- Require production approval and restrict who can deploy.
- Protect branches and environments.
- Review database deployment plans before execution.
- Record deployment logs and post-release checks.
- Plan recovery; do not assume every failed database deployment rolls back automatically.

## 13. Real-world interview scenario

**Question:** How would you implement CI/CD for a SQL Server data warehouse with SSIS packages?

**Suggested answer:**

> I would maintain the SQL database project and SSIS source in Git. Developers would create feature branches and pull requests. CI would validate and build the projects, run available automated tests and generate DACPAC and ISPAC artifacts. Approved artifacts would be deployed to DEV, tested and promoted to UAT. Production deployment would require authorization and follow change-management controls. I would secure credentials, capture deployment logs, validate ETL execution and prepare recovery procedures.

## 14. Interview questions and answers

| # | Question | Short answer |
|---|---|---|
| 1 | What is CI/CD? | Automated integration, validation, testing and release practices |
| 2 | What is CI? | Frequently integrating and validating changes |
| 3 | What is Continuous Delivery? | Keeping tested changes ready to release |
| 4 | What is Continuous Deployment? | Automatically releasing qualifying changes |
| 5 | What is a pipeline? | Sequence of automated jobs or stages |
| 6 | What is YAML? | Human-readable configuration format |
| 7 | What triggers a pipeline? | Pushes, PRs, schedules or manual events |
| 8 | What is a runner? | Environment that executes jobs |
| 9 | What is a build artifact? | Output produced by a build |
| 10 | What is a DACPAC? | SQL Server schema deployment artifact |
| 11 | What is an ISPAC? | SSIS project deployment artifact |
| 12 | What is a deployment stage? | Stage that releases an artifact |
| 13 | What is an approval gate? | Authorization required before proceeding |
| 14 | How do you secure passwords? | Secrets/variable management |
| 15 | What if a build fails? | Inspect logs and correct the cause |
| 16 | SQL Server CI/CD approach? | Build, test, package and deploy database changes |
| 17 | SSIS automated deployment? | Build ISPAC and deploy through configured tools |
| 18 | What is rollback? | Restoring a previous working state |
| 19 | What is a deployment environment? | Target such as DEV, UAT or PROD |
| 20 | Why use CI/CD? | Consistency, traceability and reduced manual effort |

## 15. Advanced troubleshooting scenarios

### SQL deployment pipeline fails

1. Identify the failed stage and read logs.
2. Check build, permissions, configuration and target connectivity.
3. Determine whether any database changes were applied.
4. Fix the cause and revalidate.
5. Redeploy only through the approved process and verify results.

### SSIS works in DEV but fails in PROD

Check connection strings, permissions, environment variables, SQL/SSIS versions, drivers, file paths and dependencies. Review SSISDB execution logs.

### Prevent accidental production deployments

Use protected environments, restricted credentials, approval gates, branch policies and controlled releases.

### Build vs deployment

A build packages/validates source into an artifact. Deployment applies the artifact to a target environment.

```text
SQL Project -> Build -> DACPAC -> Deploy -> SQL Server
```

## 16. Hands-on assignments

1. Create and run `.github/workflows/first-pipeline.yml` from Section 7.
2. Explain the SQL deployment path: Git -> PR -> Build -> DACPAC -> DEV -> UAT -> Approval -> PROD.
3. Explain the SSIS deployment path: Source -> Build -> ISPAC -> SSISDB -> Configure -> Execute -> Verify.
4. Describe where you would store secrets and why production should require approval.

## 17. Quick revision

- **Git:** Tracks source code.
- **CI:** Integrates and validates changes.
- **Continuous Delivery:** Keeps releases ready, potentially behind approval.
- **Continuous Deployment:** Releases qualifying changes automatically.
- **DACPAC:** SQL Server schema deployment artifact.
- **ISPAC:** SSIS project deployment artifact.

**One-minute interview answer:**

> CI/CD automates integration, testing and releases. CI builds and validates code changes. Continuous Delivery prepares tested artifacts for release, while Continuous Deployment automatically releases qualifying changes. For SQL Server and SSIS, I would store code in Git, build projects, generate DACPAC and ISPAC artifacts, promote them through DEV and UAT, and use approvals, secure credentials, logs and verification for production releases.

## Next tutorial

**Tutorial 05: GitHub Actions and GitLab CI/CD: Complete Hands-On Project**

---

*Educational material only. Do not upload confidential employer code, credentials, production data or connection strings to a public repository.*
