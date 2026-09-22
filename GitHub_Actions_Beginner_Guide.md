# GitHub Actions -- Complete Beginner Guide

## From Git & GitHub to CI/CD Automation

This README is designed for DevOps beginners who already know:

-   Linux basics
-   Git basics
-   GitHub basics

The goal is to learn GitHub Actions from the beginning and gradually
build practical CI/CD projects.

------------------------------------------------------------------------

# 1. What is GitHub Actions?

**GitHub Actions is a CI/CD automation platform built into GitHub.**

It allows us to automatically perform tasks when something happens in a
GitHub repository.

For example:

``` text
Developer
    |
    | git push
    v
GitHub Repository
    |
    | Trigger
    v
GitHub Actions
    |
    +----> Build
    |
    +----> Test
    |
    +----> Package
    |
    +----> Deploy
```

Without automation, a developer may have to manually:

``` text
Write code
   |
git add
   |
git commit
   |
git push
   |
Login to server
   |
Download latest code
   |
Install dependencies
   |
Run tests
   |
Build application
   |
Deploy application
```

GitHub Actions can automate many of these tasks.

------------------------------------------------------------------------

# 2. Why Do We Need GitHub Actions?

Suppose a developer pushes new code to GitHub.

We may want to automatically:

1.  Download the latest code
2.  Install required software
3.  Install application dependencies
4.  Run tests
5.  Build the application
6.  Create an artifact or Docker image
7.  Push the image to a registry
8.  Deploy the application

Instead of doing these manually every time:

``` text
git push
   |
   v
GitHub Actions
   |
   +--> Checkout code
   +--> Install dependencies
   +--> Test
   +--> Build
   +--> Package
   +--> Deploy
```

This is the basic idea of automation.

------------------------------------------------------------------------

# 3. What is CI?

CI means:

**Continuous Integration**

Developers frequently push code into a shared repository.

An automated CI process can:

``` text
Code Push
    |
    v
Checkout Code
    |
    v
Install Dependencies
    |
    v
Build
    |
    v
Test
```

The objective is to detect problems early.

### Simple definition

> CI automatically builds and tests code whenever changes are integrated
> into the repository.

------------------------------------------------------------------------

# 4. What is CD?

CD can mean:

**Continuous Delivery** or **Continuous Deployment**, depending on the
process being used.

A typical deployment flow is:

``` text
Code
  |
  v
Build
  |
  v
Test
  |
  v
Package
  |
  v
Deploy
```

GitHub Actions can be used to automate these stages.

------------------------------------------------------------------------

# 5. GitHub Actions Architecture

The basic architecture is:

``` text
Developer
    |
    | git push
    v
GitHub Repository
    |
    v
Workflow
    |
    v
Job
    |
    v
Runner
    |
    +--> Step 1
    +--> Step 2
    +--> Step 3
    +--> Step 4
```

The most important concepts are:

1.  Workflow
2.  Event
3.  Job
4.  Runner
5.  Step
6.  Action
7.  Secrets
8.  Variables
9.  Artifacts
10. Environments

A beginner should understand the first six very clearly before moving to
advanced topics.

------------------------------------------------------------------------

# 6. Important Concept 1 -- Workflow

A **workflow** is an automated process defined in a YAML file.

Example:

``` text
.github/
└── workflows/
    └── ci.yml
```

A workflow can contain:

-   Trigger conditions
-   Jobs
-   Steps
-   Permissions
-   Environment variables
-   Secrets
-   Other configuration

Example:

``` yaml
name: My First Workflow

on:
  push:
    branches:
      - main

jobs:
  hello:
    runs-on: ubuntu-latest

    steps:
      - name: Print message
        run: echo "Hello GitHub Actions"
```

------------------------------------------------------------------------

# 7. Where is the Workflow File Stored?

GitHub Actions workflow files must be stored inside:

``` text
.github/workflows/
```

Example repository:

``` text
my-project/
│
├── app.py
├── README.md
│
└── .github/
    └── workflows/
        └── ci.yml
```

Important:

``` text
.github/workflows/
```

is a special directory recognized by GitHub Actions.

------------------------------------------------------------------------

# 8. Important Concept 2 -- Event

An **event** determines when a workflow should start.

For example:

``` yaml
on:
  push:
```

means:

> Start the workflow when a push occurs.

Common events include:

``` text
push
pull_request
workflow_dispatch
schedule
```

------------------------------------------------------------------------

# 9. Push Event

Example:

``` yaml
on:
  push:
    branches:
      - main
```

Meaning:

> Run the workflow when code is pushed to the main branch.

Flow:

``` text
Developer
    |
    | git push
    v
main branch
    |
    v
Workflow starts
```

------------------------------------------------------------------------

# 10. Pull Request Event

Example:

``` yaml
on:
  pull_request:
    branches:
      - main
```

Meaning:

> Run the workflow when a pull request targets the main branch.

Typical flow:

``` text
Developer
    |
    v
Feature Branch
    |
    v
Pull Request
    |
    v
GitHub Actions
    |
    v
Build / Test
```

This is useful for checking code before it is merged.

------------------------------------------------------------------------

# 11. Manual Workflow Trigger

A workflow can also be started manually.

``` yaml
on:
  workflow_dispatch:
```

This allows the workflow to be started from the GitHub Actions
interface.

This is useful for:

-   Manual deployment
-   Testing a workflow
-   Running maintenance tasks
-   Re-running operational processes

------------------------------------------------------------------------

# 12. Multiple Events

A workflow can use more than one event.

Example:

``` yaml
on:
  push:
    branches:
      - main

  pull_request:
    branches:
      - main

  workflow_dispatch:
```

This means the workflow can run when:

-   Code is pushed to `main`
-   A pull request targets `main`
-   A user manually starts it

------------------------------------------------------------------------

# 13. Important Concept 3 -- Job

A **job** is a collection of steps that are executed together on a
runner.

Example:

``` yaml
jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Step 1
        run: echo "Build started"

      - name: Step 2
        run: echo "Building application"
```

Here:

``` text
Workflow
   |
   v
Job: build
   |
   +--> Step 1
   |
   +--> Step 2
```

A workflow can contain multiple jobs.

------------------------------------------------------------------------

# 14. Multiple Jobs

Example:

``` yaml
jobs:

  build:
    runs-on: ubuntu-latest

    steps:
      - run: echo "Building application"

  test:
    runs-on: ubuntu-latest

    steps:
      - run: echo "Testing application"
```

Conceptually:

``` text
Workflow
   |
   +----> Build Job
   |
   +----> Test Job
```

By default, independent jobs can run independently.

Later, we can define dependencies between jobs.

------------------------------------------------------------------------

# 15. Important Concept 4 -- Runner

A **runner** is the machine that executes a GitHub Actions job.

Example:

``` yaml
runs-on: ubuntu-latest
```

This tells GitHub to execute the job on an Ubuntu runner.

Think of it as:

``` text
GitHub
   |
   v
Ubuntu Runner
   |
   +--> Linux commands
   +--> Git
   +--> Build tools
   +--> Tests
   +--> Scripts
```

For beginners, use:

``` yaml
runs-on: ubuntu-latest
```

------------------------------------------------------------------------

# 16. Why Linux Knowledge is Important

GitHub Actions commonly runs jobs on Linux runners.

Your existing Linux knowledge can therefore be used directly.

For example:

``` yaml
- name: Show current directory
  run: pwd

- name: List files
  run: ls -la

- name: Show current user
  run: whoami

- name: Show system information
  run: uname -a

- name: Show date
  run: date
```

These are normal Linux commands.

The difference is that GitHub Actions executes them automatically on the
runner.

------------------------------------------------------------------------

# 17. Important Concept 5 -- Step

A **step** is an individual task inside a job.

Example:

``` yaml
steps:

  - name: Print message
    run: echo "Hello"

  - name: Show files
    run: ls -la

  - name: Show directory
    run: pwd
```

Think:

``` text
Job
 |
 +--> Step 1
 |
 +--> Step 2
 |
 +--> Step 3
```

Steps normally execute in order within a job.

------------------------------------------------------------------------

# 18. Important Concept 6 -- Action

An **Action** is a reusable piece of automation.

Example:

``` yaml
- name: Checkout repository
  uses: actions/checkout@v4
```

Here:

``` text
uses:
```

means we are using an existing action.

Compare:

### Run a command

``` yaml
run: ls -la
```

### Use an action

``` yaml
uses: actions/checkout@v4
```

Simple rule:

``` text
run  = execute a command
uses = use an existing action
```

------------------------------------------------------------------------

# 19. What Does Checkout Mean?

A GitHub Actions runner is a fresh execution environment.

Our repository files need to be available inside that environment.

We commonly use:

``` yaml
- name: Checkout repository
  uses: actions/checkout@v4
```

Concept:

``` text
GitHub Repository
       |
       | checkout
       v
GitHub Runner
       |
       v
Repository files available
```

After checkout, commands can work with the project files.

------------------------------------------------------------------------

# 20. Basic GitHub Actions Workflow Structure

Memorize this basic structure:

``` yaml
name: Workflow Name

on:
  push:
    branches:
      - main

jobs:

  job-name:

    runs-on: ubuntu-latest

    steps:

      - name: Step 1
        run: command

      - name: Step 2
        run: command
```

The mental model is:

``` text
Workflow
   |
   +--> Event
   |
   +--> Job
          |
          +--> Runner
          |
          +--> Steps
```

------------------------------------------------------------------------

# 21. Project 1 -- Your First GitHub Actions Workflow

## Objective

Learn:

-   Workflow
-   Event
-   Job
-   Runner
-   Step
-   Linux commands
-   GitHub Actions logs

------------------------------------------------------------------------

## Step 1 -- Create Repository

Create a GitHub repository:

``` text
github-actions-beginner
```

Clone it:

``` bash
git clone <repository-url>
cd github-actions-beginner
```

------------------------------------------------------------------------

## Step 2 -- Create a File

Create:

``` text
hello.txt
```

Add:

``` text
Hello GitHub Actions
```

------------------------------------------------------------------------

## Step 3 -- Create Workflow Directory

``` bash
mkdir -p .github/workflows
```

Create:

``` text
.github/workflows/hello.yml
```

------------------------------------------------------------------------

## Step 4 -- Add Workflow

``` yaml
name: My First Workflow

on:
  push:
    branches:
      - main

jobs:

  first-job:

    runs-on: ubuntu-latest

    steps:

      - name: Print message
        run: echo "Hello from GitHub Actions"

      - name: Show current directory
        run: pwd

      - name: List files
        run: ls -la

      - name: Show current user
        run: whoami

      - name: Show date
        run: date

      - name: Show Linux information
        run: uname -a
```

------------------------------------------------------------------------

## Step 5 -- Push to GitHub

``` bash
git add .
git commit -m "Add first GitHub Actions workflow"
git push origin main
```

------------------------------------------------------------------------

## Step 6 -- Open GitHub Actions

Go to:

``` text
GitHub Repository
        |
        v
Actions
        |
        v
My First Workflow
```

Click the workflow run.

Then open:

``` text
first-job
```

You will see the individual steps and their logs.

------------------------------------------------------------------------

## Step 7 -- Understand What Happened

The complete process was:

``` text
git push
   |
   v
GitHub receives code
   |
   v
push event detected
   |
   v
Workflow starts
   |
   v
Ubuntu runner created
   |
   v
first-job starts
   |
   v
Linux commands execute
   |
   v
Logs generated
   |
   v
Job completes
```

------------------------------------------------------------------------

# 22. Project 2 -- Checkout Repository and Inspect Files

## Objective

Understand:

-   `actions/checkout`
-   Repository files
-   Runner
-   Linux commands

Workflow:

``` yaml
name: Checkout Demo

on:
  push:
    branches:
      - main

jobs:

  inspect:

    runs-on: ubuntu-latest

    steps:

      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Show current directory
        run: pwd

      - name: List repository files
        run: ls -la

      - name: Display hello.txt
        run: cat hello.txt
```

------------------------------------------------------------------------

## Expected Flow

``` text
GitHub Repository
       |
       v
Checkout
       |
       v
Ubuntu Runner
       |
       v
Repository files
       |
       +--> pwd
       +--> ls -la
       +--> cat hello.txt
```

------------------------------------------------------------------------

# 23. Project 3 -- Linux Automation

## Objective

Use your Linux knowledge inside GitHub Actions.

Create:

``` text
.github/workflows/linux.yml
```

Use:

``` yaml
name: Linux Automation

on:
  push:
    branches:
      - main

jobs:

  linux-commands:

    runs-on: ubuntu-latest

    steps:

      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Show user
        run: whoami

      - name: Show directory
        run: pwd

      - name: List files
        run: ls -la

      - name: Show Linux information
        run: uname -a

      - name: Show date
        run: date

      - name: Show Git version
        run: git --version
```

------------------------------------------------------------------------

# 24. Project 4 -- Shell Script with GitHub Actions

Now connect Linux shell scripting with GitHub Actions.

Create:

``` text
system-info.sh
```

Content:

``` bash
#!/bin/bash

echo "===== SYSTEM INFORMATION ====="

echo "Current User:"
whoami

echo "Current Directory:"
pwd

echo "Hostname:"
hostname

echo "Date:"
date

echo "Linux Information:"
uname -a

echo "Disk Usage:"
df -h
```

Make it executable:

``` bash
chmod +x system-info.sh
```

Test locally:

``` bash
./system-info.sh
```

Then create:

``` text
.github/workflows/system-info.yml
```

Workflow:

``` yaml
name: System Information

on:
  push:
    branches:
      - main

jobs:

  system-info:

    runs-on: ubuntu-latest

    steps:

      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Make script executable
        run: chmod +x system-info.sh

      - name: Run system information script
        run: ./system-info.sh
```

Now the Linux script runs automatically whenever code is pushed to
`main`.

------------------------------------------------------------------------

# 25. Project 5 -- Understand Multiple Steps

Create:

``` yaml
name: Multiple Steps Demo

on:
  push:
    branches:
      - main

jobs:

  demo:

    runs-on: ubuntu-latest

    steps:

      - name: Step 1
        run: echo "Starting workflow"

      - name: Step 2
        run: echo "Checking Linux"

      - name: Step 3
        run: uname -a

      - name: Step 4
        run: pwd

      - name: Step 5
        run: ls -la

      - name: Step 6
        run: echo "Workflow completed"
```

Ask the student:

> Which step runs first?

> Which step runs second?

> What happens if one step fails?

This helps them understand workflow execution and logs.

------------------------------------------------------------------------

# 26. Project 6 -- Build a Simple CI Pipeline

Now introduce the concept of CI.

Create a simple shell project:

``` text
simple-ci/
│
├── app.sh
│
└── .github/
    └── workflows/
        └── ci.yml
```

`app.sh`:

``` bash
#!/bin/bash

echo "Application is running"
```

Workflow:

``` yaml
name: Simple CI

on:
  push:
    branches:
      - main

jobs:

  test:

    runs-on: ubuntu-latest

    steps:

      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Make script executable
        run: chmod +x app.sh

      - name: Run application
        run: ./app.sh

      - name: Test completed
        run: echo "CI pipeline completed successfully"
```

This is a very simple first CI pipeline.

------------------------------------------------------------------------

# 27. Understanding Success and Failure

GitHub Actions determines whether a step succeeded based on its result.

Example:

``` yaml
- name: Successful command
  run: echo "Success"
```

This normally succeeds.

Example:

``` yaml
- name: Failed command
  run: exit 1
```

This intentionally fails.

Flow:

``` text
Step
 |
 +---- Success --> Continue
 |
 +---- Failure --> Job normally stops
```

This is important because CI pipelines should stop when required checks
fail.

------------------------------------------------------------------------

# 28. Project 7 -- Pull Request CI

Now introduce a more realistic development process.

Workflow:

``` yaml
name: Pull Request CI

on:
  pull_request:
    branches:
      - main

jobs:

  check:

    runs-on: ubuntu-latest

    steps:

      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Check files
        run: ls -la

      - name: Run basic test
        run: echo "Tests completed"
```

Process:

``` text
Developer
   |
   v
Feature Branch
   |
   v
Pull Request
   |
   v
GitHub Actions
   |
   v
Build / Test
   |
   v
Review
   |
   v
Merge
```

------------------------------------------------------------------------

# 29. Important Concept -- Secrets

Never put passwords, API keys, tokens, or private credentials directly
into workflow files.

Bad:

``` yaml
password: mypassword123
```

Do not do this.

Instead, use GitHub Secrets.

Typical secrets include:

``` text
DOCKER_USERNAME
DOCKER_TOKEN
AWS_ACCESS_KEY
AWS_SECRET_KEY
SSH_PRIVATE_KEY
```

Secrets can be referenced using:

``` yaml
${{ secrets.SECRET_NAME }}
```

Example:

``` yaml
- name: Use secret
  run: echo "${{ secrets.MY_SECRET }}"
```

Do not print real secrets into logs.

------------------------------------------------------------------------

# 30. Where to Create Secrets

Repository:

``` text
Settings
   |
   v
Secrets and variables
   |
   v
Actions
   |
   v
New repository secret
```

Then create the required secret.

Example:

``` text
Name:
DOCKER_USERNAME

Value:
your-docker-username
```

------------------------------------------------------------------------

# 31. Important Concept -- Variables

Variables are values used by workflows or jobs.

Example:

``` yaml
env:
  APP_NAME: my-application
```

Then:

``` yaml
- name: Display application name
  run: echo "$APP_NAME"
```

Concept:

``` text
Environment Variable
        |
        v
Workflow / Job / Step
        |
        v
Command
```

------------------------------------------------------------------------

# 32. Important Concept -- Artifacts

An **artifact** is a file or collection of files produced by a workflow
and stored so it can be downloaded or used later.

Examples:

``` text
Build package
ZIP file
Test report
Log file
Compiled application
```

Concept:

``` text
Build
  |
  v
Generated files
  |
  v
Artifact
  |
  v
Download / Next Job
```

Artifacts are useful when one workflow needs to preserve or pass build
output.

------------------------------------------------------------------------

# 33. Important Concept -- Job Dependencies

Suppose we have:

``` text
Build
  |
  v
Test
  |
  v
Deploy
```

We don't want Deploy to start before Build and Test finish successfully.

GitHub Actions supports job dependencies using:

``` yaml
needs:
```

Example:

``` yaml
jobs:

  build:
    runs-on: ubuntu-latest

    steps:
      - run: echo "Build completed"

  test:
    needs: build
    runs-on: ubuntu-latest

    steps:
      - run: echo "Test completed"

  deploy:
    needs: test
    runs-on: ubuntu-latest

    steps:
      - run: echo "Deploy completed"
```

Flow:

``` text
Build
  |
  v
Test
  |
  v
Deploy
```

------------------------------------------------------------------------

# 34. Important Concept -- Complete CI/CD Flow

After understanding the basics, the student should understand this
architecture:

``` text
Developer
    |
    | git push
    v
GitHub
    |
    v
GitHub Actions
    |
    v
Checkout
    |
    v
Build
    |
    v
Test
    |
    v
Package
    |
    v
Deploy
```

This is the main concept to remember.

------------------------------------------------------------------------

# 35. Final Beginner Project

## Project: GitHub Actions CI Pipeline

### Objective

Build a small project that automatically:

1.  Starts when code is pushed
2.  Checks out the repository
3.  Runs Linux commands
4.  Runs a shell script
5.  Performs a basic test
6.  Reports success or failure

Repository:

``` text
github-actions-ci-project/
│
├── app.sh
├── test.sh
├── README.md
│
└── .github/
    └── workflows/
        └── ci.yml
```

------------------------------------------------------------------------

## Step 1 -- Create `app.sh`

``` bash
#!/bin/bash

echo "DevOps application started"
```

------------------------------------------------------------------------

## Step 2 -- Create `test.sh`

``` bash
#!/bin/bash

if [ -f app.sh ]; then
    echo "TEST PASSED: app.sh exists"
    exit 0
else
    echo "TEST FAILED: app.sh not found"
    exit 1
fi
```

------------------------------------------------------------------------

## Step 3 -- Test Locally

``` bash
chmod +x app.sh
chmod +x test.sh

./app.sh
./test.sh
```

Expected:

``` text
DevOps application started

TEST PASSED: app.sh exists
```

------------------------------------------------------------------------

## Step 4 -- Create Workflow

Create:

``` text
.github/workflows/ci.yml
```

Add:

``` yaml
name: DevOps CI Pipeline

on:
  push:
    branches:
      - main

jobs:

  build-and-test:

    runs-on: ubuntu-latest

    steps:

      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Show Linux information
        run: uname -a

      - name: Show project files
        run: ls -la

      - name: Make scripts executable
        run: |
          chmod +x app.sh
          chmod +x test.sh

      - name: Run application
        run: ./app.sh

      - name: Run test
        run: ./test.sh

      - name: Pipeline completed
        run: echo "CI pipeline completed successfully"
```

------------------------------------------------------------------------

# 36. Final Project Flow

``` text
Developer
    |
    | git push
    v
GitHub Repository
    |
    | push event
    v
GitHub Actions
    |
    v
Ubuntu Runner
    |
    v
Checkout Repository
    |
    v
Linux Information
    |
    v
Check Project Files
    |
    v
Make Scripts Executable
    |
    v
Run Application
    |
    v
Run Test
    |
    v
Pipeline Success
```

------------------------------------------------------------------------

# 37. What the Student Should Be Able to Explain

After completing these projects, the student should be able to answer:

### What is GitHub Actions?

> GitHub Actions is a GitHub-native automation platform used to automate
> software development workflows such as build, test, and deployment.

### What is a workflow?

> A workflow is an automated process defined in a YAML file.

### Where is a workflow stored?

``` text
.github/workflows/
```

### What is an event?

> An event determines when a workflow starts.

Examples:

``` text
push
pull_request
workflow_dispatch
schedule
```

### What is a job?

> A job is a group of steps executed on a runner.

### What is a runner?

> A runner is the machine that executes the job.

### What is a step?

> A step is an individual task inside a job.

### What is an action?

> An action is a reusable automation component.

### What is `run`?

> `run` executes a command or script.

### What is `uses`?

> `uses` invokes an existing action.

### What is checkout?

> Checkout makes the repository code available in the runner.

------------------------------------------------------------------------

# 38. Learning Roadmap

Follow this order:

``` text
LEVEL 1 – FOUNDATION
│
├── What is GitHub Actions?
├── CI/CD basics
├── Workflow
├── Event
├── Job
├── Runner
└── Step

        ↓

LEVEL 2 – PRACTICAL BASICS
│
├── YAML structure
├── push
├── pull_request
├── workflow_dispatch
├── run
├── uses
└── actions/checkout

        ↓

LEVEL 3 – LINUX AUTOMATION
│
├── Linux commands
├── Shell scripts
├── Environment variables
├── Exit codes
└── Basic testing

        ↓

LEVEL 4 – CI
│
├── Build
├── Test
├── Job dependencies
├── Artifacts
└── Failure handling

        ↓

LEVEL 5 – SECURITY
│
├── Secrets
├── Variables
├── Permissions
└── Secure credential handling

        ↓

LEVEL 6 – DOCKER
│
├── Docker build
├── Docker login
├── Docker image
└── Docker Hub

        ↓

LEVEL 7 – DEPLOYMENT
│
├── AWS
├── EC2
├── SSH
├── Docker deployment
└── Complete CI/CD pipeline
```

------------------------------------------------------------------------

# 39. Recommended Teaching Order for a Beginner

Do **not** teach everything in one class.

Use this sequence:

### Class 1

``` text
What is GitHub Actions?
CI/CD
Workflow
Event
Job
Runner
Step
```

### Class 2

``` text
First workflow
Linux commands
GitHub Actions logs
```

### Class 3

``` text
Checkout
run vs uses
Shell scripts
```

### Class 4

``` text
push
pull_request
workflow_dispatch
```

### Class 5

``` text
Build
Test
Job dependencies
Failure handling
```

### Class 6

``` text
Secrets
Variables
Artifacts
```

### Class 7

``` text
Docker + GitHub Actions
```

### Class 8

``` text
Docker Hub + GitHub Actions
```

### Class 9+

``` text
AWS EC2
Deployment
Complete CI/CD Project
```

------------------------------------------------------------------------

# 40. The Main Mental Model

The student should remember this one diagram:

``` text
                  GITHUB ACTIONS
                       |
                       v
              ┌─────────────────┐
              │    WORKFLOW     │
              └────────┬────────┘
                       |
                    EVENT
                       |
                       v
                 ┌───────────┐
                 │    JOB    │
                 └─────┬─────┘
                       |
                    RUNNER
                       |
                       v
                 ┌───────────┐
                 │   STEPS   │
                 └─────┬─────┘
                       |
          ┌────────────┴────────────┐
          v                         v
        `run`                     `uses`
          |                         |
    Linux command             GitHub Action
```

Then eventually:

``` text
Git Push
   ↓
GitHub
   ↓
GitHub Actions
   ↓
Checkout
   ↓
Build
   ↓
Test
   ↓
Docker Build
   ↓
Docker Hub
   ↓
AWS EC2
   ↓
Docker Container
   ↓
Live Application
```

This is the complete learning path from the student's current **Linux +
Git + GitHub** knowledge toward a real DevOps CI/CD workflow.
