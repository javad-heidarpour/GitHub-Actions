# A Simple Guide to GitHub Actions

**Author: Javad Heidarpour**

## 1. What is GitHub Actions?

GitHub Actions is a service built into GitHub that helps automate repetitive tasks in a software project. For example, you can configure it to run your tests automatically whenever you push code to a repository.

A set of automated instructions is commonly called a **workflow**.

## 2. What can it do?

- Run tests whenever code changes
- Check code quality and formatting
- Check dependencies and some security issues
- Build an application for release
- Deploy an application to a server when securely configured
- Run scheduled tasks, such as periodic reports

## 3. Main concepts

| Term | Simple explanation |
|---|---|
| Workflow | A set of automated instructions |
| Event / Trigger | An event that starts a workflow, such as a push |
| Job | A group of tasks within a workflow |
| Step | A command or action inside a job |
| Runner | The environment where commands run |
| Action | A reusable unit of work |
| Secret | A protected value, such as an access token or password |

## 4. How does a workflow run?

Imagine that you change a file and push your changes to GitHub:

1. You push your changes to the repository.
2. GitHub detects the push event.
3. The configured workflow starts.
4. A runner environment is prepared.
5. The defined commands run, such as installing dependencies and running tests.
6. The result appears in the repository's Actions tab.

If a test fails, you can inspect its logs and fix the problem before releasing the application.

## 5. Where do workflow files go?

GitHub Actions workflow files belong in this directory:

```text
.github/workflows/
```

They are usually written with the `.yml` or `.yaml` extension. Each file can define a separate workflow.

## 6. A simple example

Create a file named `.github/workflows/hello.yml`:

```yaml
name: First Workflow

on:
  push:
    branches: [ main ]
  workflow_dispatch:

jobs:
  say-hello:
    runs-on: ubuntu-latest

    steps:
      - name: Show a message
        run: echo "Hello from GitHub Actions!"
```

### Understanding the example

- `name`: The workflow name shown on GitHub.
- `on`: Defines the events that start the workflow.
- `push`: Starts the workflow when changes are pushed.
- `branches: [ main ]`: Limits automatic runs to the main branch.
- `workflow_dispatch`: Allows you to start the workflow manually from the Actions page.
- `jobs`: Defines the jobs in the workflow.
- `say-hello`: The ID of this job; you can choose another name.
- `runs-on`: Selects the execution environment. This example uses an Ubuntu runner.
- `steps`: Lists the instructions that run in order.
- `run`: Executes a command in the shell.
- `echo`: Prints text to the output.

## 7. Running a workflow manually

To run it manually:
1. Open your GitHub repository.
2. Select the Actions tab.
3. Choose the workflow.
4. Click Run workflow.
5. Select the branch and start the run.

The workflow file must include the `workflow_dispatch` event for the manual-run option to appear.

## 8. Checking results and errors

The Actions tab shows previous workflow runs. A run commonly has one of these statuses:

- Green / successful: all required steps completed successfully.
- Red / failed: at least one step failed.
- In progress: the run has not finished.
- Cancelled: the run was stopped.

To investigate a failure, open the run and inspect the logs for the relevant job and step.

## 9. What is a Secret?

A workflow may need a password, token, or access key to connect to another service. Never place these values directly in a YAML file or source code.

Instead:
1. Open your repository's Settings.
2. Go to Secrets and variables, then Actions.
3. Create a Repository Secret.
4. Read it in your workflow using `${{ secrets.SECRET_NAME }}`.

Example:

```yaml
- name: Use a secret
  env:
    SERVICE_TOKEN: ${{ secrets.SERVICE_TOKEN }}
  run: |
    if [ -n "$SERVICE_TOKEN" ]; then
      echo "Secret is available"
    fi
```

**Warning:** Do not print secret values with commands such as `echo "$SERVICE_TOKEN"`. Limit workflow access to secrets and use the minimum permissions required.

## 10. Useful recommendations

- Start by automating tests and code checks. Add deployment later.
- Review the versions of third-party Actions you use and, where practical, pin them to a trusted version.
- Keep the workflow's `permissions` as limited as possible.
- Use Secrets for sensitive values; never commit credentials to the repository.
- A successful workflow does not prove that an application is completely error-free. It only confirms that the configured steps passed.
- Usage limits and costs depend on your account, runner type, and consumption.

## 11. Summary

GitHub Actions automates parts of the software development process. Start with a simple workflow that runs tests, then gradually add quality checks, builds, and controlled deployments.

**Author: Javad Heidarpour**

- LinkedIn: https://www.linkedin.com/in/javad-heidarpour/
- GitHub: https://github.com/javad-heidarpour
