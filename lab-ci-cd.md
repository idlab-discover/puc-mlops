# MLOps - CI/CD

## What are we building?

The goal of the lab is an introduction on how to use the Github Actions framework to manage the lifecycle of an (ML) application. Starting from a developer committing code to a code repository all the way to staging and production where the code is ready to be used and/or tested.

The architecture you will built looks like this:

![final architecture](./images/final-architecture.png)

The lab is split into multiple sections were we will built the CI/CD pipeline step by step. We will start from a small python application and setup automated test runs. Secondly, once the application is ready for release a new container image will be built and pushed to a remote container registry. Lastly we will write new deployment files to run the newly released application on a Kubernetes platform. 

## Section 0: Exploring the repositories

A Github organization has been set up and you can see two repositories available to your account.

### Repository mlops-app-USERNAME

This repository stores the code for the application and or models and has the following structure:
```
mlops-test
├── app
│   ├── config.json
│   ├── datasplitter.py
│   ├── main.py
│   ├── requirements.txt
│   └── test_config.py
├── Dockerfile
└── README.md
```
The `app` directory stores all application code and tests while the `Dockerfile` is used to build the application. 

### Repository mlops-deploy-USERNAME
```
mlops-deploy
|-- kubernetes
    |-- deployment.yaml
    |-- service.yaml
```
The `kubernetes` directory stores all manifests needed to deploy the app to a k8s cluster.

## Section 1: Continuous Integration

### Goal
In this section we will take a look at how we can use [Github Actions](https://docs.github.com/en/actions) to automatically run our test suite.

Github Actions is a solution specific to Github but many similar solutions exists and they usually operate in the same way. They use a common configuration file or directory which describes the desired CI/CD actions that should be followed when certain events occur inside the repository. For Github Actions this is a hidden `.github/workflows` directory located in the root of the repository.

Before we get started with using the Github Actions framework we have to go over some of the basic concepts.

![Github Actions Concepts](./images/actions-concepts.png)
- **Event**: something that happens in your repository (push request, commit, tag, ...) and triggers a workflow.
- **Workflow**: an automated process defined in a YAML file in `.github/workflows/`. It contains one or more jobs.
- **Job**: a set of steps that runs on one runner. Jobs run in parallel by default.
- **Step**: a single task in a job, either a shell command or a reusable action.
- **Runner**: a machine which runs workflows.

A more in depth explanation of these terms can be found in the [official documentation](https://docs.github.com/en/actions/get-started/understand-github-actions).

We will create two workflows, a testing workflow and release workflow. The testing workflow will be ran on every commit and with each release. The release workflow will only run when we set a new application version tag and will call the testing workflow to first check if the version passes the testing suite before releasing and deploying.

### Workflow 1: testing

![Workflow 1 - testing](./images/test-workflow.png)

Let's start by creating a testing workflow. Github provides a basic template from which you can start. In the Github repository, navigate to the `Actions` tab and click the `New workflow` button. In the search bar enter `python` and chose the `Python application` config. Most of the config can be kept and their meaning can be found in the (reference)[https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax]. 

One thing we have to change is where the job is run. For this workshop we are hosting runners on our infrastructure and these are available to every repository inside the organization. You can see the different runners by looking into the actions tab and selecting `Runners` in the column on the left. There you can see two types of runners, ones that Github provides which have on use limitations and or locked behind a subscription, and self-hosted runners. In the self-hosted runners tab you should see a list with available runners which are waiting for jobs to execute. 

👉 Update the workflow manifest to select the runner to our self-hosted pool.

```yaml
jobs:
  build:

    runs-on: self-hosted
```

The `runs-on` field expects a label, so do not use the name of a runner but use the label `self-hosted`. You can save this workflow and check if it is working by pushing a commit to the main branch. Once committed you will see a new entry in the `Actions` tab showing the execution of the workflow.

## Section 2: Continuous Deployment

![Workflow 2 - Release](./images/release-workflow.png)

### Release Workflow (1): Packaging the application


Next we will create a new workflow, we will call this workflow `release`. This workflow runs when we want to publish a new version of the application in contrary to the previous test workflow which should run on each commit. To implement this git has the concept of "tagging". A tag can be added to a commit and indicates a new release point of the codebase. The [git docs](https://git-scm.com/book/en/v2/Git-Basics-Tagging) describe how tagging works by using the cli. For now we just want our application tests to run and a docker image to be build and pushed to our private container registry.

👉 Create a new release workflow. You can start from the workflow template `Publish Docker Container`. 

> [!NOTE]
> if you start from the workflow template, remove the `Install cosign`and `Sign the published Docker image` steps.

The template provides a good start but requires changes to fit our use case. Let's start with the first field in the workflow `on`. This says when the workflow has to run and gives us a example configuration:
```yaml
on:
  schedule:
    - cron: '39 22 * * *'
  push:
    branches: [ "main" ]
    # Publish semver tags as releases.
    tags: [ 'v*.*.*' ]
  pull_request:
    branches: [ "main" ]
```
This workflow runs on three different events. Firstly, it runs on a set schedule, utilizing the concept of "nightly builds" where your application is packaged each day and can be released as a "bleeding edge" release. This is quite useful when users are experimenting with new features and require the latest fixes and commits to the codebase. The seconds event is when the main branch receives a new commit, this can be a normal commit or a pull request. Finally the workflow is executed when a new tag is set. The tag has a set format like `v1.2.3`.

👉 Change the `on` field to only run when a new tag `"v*"` is pushed.

The second field is the `env` config. This set the environment variables which can be referenced in the workflow steps. We will not use a public container registry such as Dockerhub but use our own hosted Harbor registry located at mlopslab.ilabt.imec.be:444. You will need to set three environment variables:
- `HARBOR_SERVER`: the url to the Harbor container registry, you can set this to `mlopslab.ilabt.imec.be:444`.
- `HARBOR_REPO`: TODO what should this be?
- `IMAGE_NAME`: use the name of the github repository as the name of the image. 

TODO explain contexts and link to the needed context reference docs: https://docs.github.com/en/actions/reference/workflows-and-actions/contexts#github-context 

TODO image name will probably only work with all lowercase repo names! testing needed

👉 Set the three environment variables.

Actions can consist of multiple interdependent jobs. If you started from the `Publish Docker Container` template, you have a single `build` job, but none of the steps perform any checks on the code and the build process might fail for any number of reasons. To fix this, add a `test` job to the workflow that references a secondary `test` workflow. You can use the `Python application` template as an inspiration on how create a workflow for basic syntax and build validation of a Python application. Jobs can reference each other through the `needs` keyword, requiring them to complete before the current job continues execution.

👉 Ensure that the `test` workflow runs first and needs to succeed before running the release steps.

For basic security reasons, a Docker login step is required in the build job before pushing the image after the build step. For the `Publish Docker Container` workflow, this step is already included, otherwise you can use the `docker/login-action` v3.0.0. In either case, the login credentials need to be updated. To avoid entering your password in the repository itself, be sure to configure your Harbor username and password as GitHub secrets in your account. Account secrets can be referenced in job steps similarly to environment variables.

👉 Set the Harbor login credentials via secrets and use them in the `Log in to container registry` step.

TODO show them how to check if the workflow works until this point.


### Release Workflow (2): Deploying the application

The final step of the release workflow is deploying the latest version of the application. To test this we will deploy the application on a Kubernetes cluster. Running the application on Kubernetes is done by updating a deployment file in your `mlops-deploy-USERNAME` repository. On each release, update the version of the container image and push the changes to the repository.

On the Kubernetes there is a GitOps process running using ArgoCD which will automatically deploy the changes to the cluster.

TODO github apps

TODO move argocd gitops to separate section? extra lab?

### Release Workflow (3): Cleanup

TODO discuss environment cleanup + implications of runner user and leftover files in other locations than working dir

### Self-hosted runner security
TODO:
- Minimize use of files outside the working directory, even ~/
- Cleanup job/step
- Build images?
- Compare DooD, Buildah, Buildkit
- Running in build container: change example code below for our deployment
```
jobs:
  build:
    runs-on: self-hosted
    container:
      image: quay.io/buildah/stable:latest
      options: --security-opt seccomp=unconfined --security-opt apparmor=unconfined
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Log in to GitHub Container Registry
        run: |
          buildah login -u "${{ github.actor }}" -p "${{ secrets.GITHUB_TOKEN }}" ghcr.io

      - name: Build and push image
        run: |
          buildah bud \
            --storage-driver=vfs \
            --isolation=chroot \
            -t "ghcr.io/${{ github.repository }}:latest" \
            .
          buildah push --storage-driver=vfs "ghcr.io/${{ github.repository }}:latest"
```

- Buildkit via host system/Docker Compose/K8s
```
- name: Set up Docker Buildx
  uses: docker/setup-buildx-action@v3
  with:
    driver: remote
    endpoint: tcp://buildkitd:1234

- name: Build and push
  uses: docker/build-push-action@v6
  with:
    context: .
    push: true
    tags: ghcr.io/${{ github.repository }}:latest
```
