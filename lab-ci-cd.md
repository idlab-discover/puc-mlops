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
- `HARBOR_REPO`: set this to `library`.
- `IMAGE_NAME`: use the name of the github repository as the name of the image. 


> [!TIP]
> Github actions provides contexts that you can use inside the workflow. Contexts are variables and secrets that can be accessed inside a workflow and can for instance be used to inject sensitive information like passwords or runtime config like tokens. The full context reference can be found [here](https://docs.github.com/en/actions/reference/workflows-and-actions/contexts#github-context). 
>
> One of the contexts is the environment context. You can use the `${{ env.HARBOR_SERVER }}` syntax to inject an environment into the workflow. The other contexts you will need are the `github`, `secrets` and `steps` contexts.

👉 Set the three environment variables.

Actions can consist of multiple interdependent jobs. If you started from the `Publish Docker Container` template, you have a single `build` job, but none of the steps perform any checks on the code and the build process might fail for any number of reasons. To fix this, we'll add a job to the workflow that references a secondary `test` workflow. Jobs can reference each other through the `needs` keyword, requiring them to complete before the current job continues execution.

👉 Ensure that the `test` workflow that you created earlier runs first and needs to succeed before running the release steps.

For basic security reasons, a Docker login step is required in the build job before pushing the image after the build step. For the `Publish Docker Container` workflow, this step is already included, otherwise you can use the `docker/login-action` v3.0.0. In either case, the login credentials need to be updated. To avoid entering your password in the repository itself, be sure to configure your Harbor username and password as GitHub secrets in your account. Account secrets can be referenced in job steps similarly to environment variables.

> [!TIP]
> The full path name of your image must not contain any uppercase letters. for instance the image `mlopslab.ilabt.imec.be:444/library/pucmlops/mlops-app-x:0.0.2` containers no uppercase letters and is a valid name. If you build the image name inside the workflow manually you will need to keep this in mind. Building the image tag manually like so: `${{ env.HARBOR_SERVER }}/${{ env.HARBOR_REPO }}/${{ github.repository }}` might not work if the repository name contains uppercase letters. 
>
> If you use the `docker/metadata-action` action this will not be an issue since the action will make the lowercase conversion for you.

👉 Set the Harbor login credentials via secrets and use them in the `Log in to container registry` step.

TODO tell them where to find the harbor credentials

You can check whether your actions are properly triggered in Github's action menu. This lists all workflow runs by default, although you can filter by workflow name in the left menu. Clicking on any run shows the full details of all steps, and allows you to go through the logs to find any issues.

![Actions Menu &  Build List](./images/actionsmenu.png)

In the following run, for example, the publish stage failed with a generic Docker error code. Clicking on the "publish" step in the overview on top will show the full logs for that step, including stack traces.

![Failed Build](./images/actionsfailedbuild.png)

If your build process is completely successful up to this point, you should be able to log in to Harbor and see your image as shown in the screenshot below. To log in to Harbor and see this menu:
- Open https://mlopslab.ilabt.imec.be:444/ and use the login credentials from your assignment repository
- Go to the "Projects" menu
- Select the "library" project
- Check the list to see if your image is uploaded

![Harbor Library Contents](./images/harborlibrary.png)

### Release Workflow (2): Deploying the application

The final step of the release workflow is deploying the latest version of the application. To test this we will deploy the application on a Kubernetes cluster. Running the application on Kubernetes is done by updating a deployment file in your `mlops-deploy-USERNAME` repository. On each release, update the version of the container image and push the changes to the repository.

Our release workflow needs to write to a repository it doesn't run in, and by default GitHub doesn't allow that.  Every workflow run gets an automatic `GITHUB_TOKEN`, but that token only works on the repository the workflow belongs to. It can't clone or push to your manifest repo. So the workflow needs its own credential for the manifest repo, and that's what a GitHub App gives us.

**Github App**

A [GitHub App](https://docs.github.com/en/apps/overview) is an identity on GitHub that isn't a person: automation can act as the app, with exactly the permissions it has been given. Github apps are wildly used and you probably already encountered them while browsing repositories. Think of bots that respond to pull requests and services like Dependabot all work with github apps. Security wise they are also built with automation in mind, to quote the docs:

> GitHub Apps use fine-grained permissions, give the user more control over which repositories the app can access, and use short-lived tokens. These properties can harden the security of the app by limiting the damage that could be done if the app's credentials were leaked.

Using a github app requires two steps: registration and installation. During registration you create the app's definition, you name it, set the permissions and create a private key that is used to identify the app when used. The installation is done (for this exercise) on the origination level. The owner of the org approves the app install on the selected repositories. When the release workflow runs, the following things will happen:
1.  The workflow reads the app's private key from your app repo's secrets.
2.  The create-github-app-token action uses the key to prove to GitHub that it is your app, and asks for a token for the manifest repo.
3.  GitHub checks that your app is installed on that repo and returns a token that expires in one hour.
4.  actions/checkout uses the token to clone the manifest repo, and git push uses it to push the updated `deployment.yaml`.

The app only needs to be installed on the `mlops-deploy-X` repository and not on the `mlops-app-X` repository. The workflow does not need it there since a workflow automatically receives a `GITHUB_TOKEN` variable which already grants permissions to the repository which runs the workflow.

👉 Create a github app and register it on your deploy repo. Follow the steps below.
1. Register an app under your personal account, with only "Contents: read and write" permission, installable on any account. [Registering a GitHub App](https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/registering-a-github-app), [Choosing permissions](https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/choosing-permissions-for-a-github-app), [Making an app public or private](https://docs.github.com/en/apps/creating-github-apps/setting-up-a-github-app/making-a-github-app-public-or-private).
2. Generate a private key and note the app's client ID. [Managing private keys for GitHub Apps](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/managing-private-keys-for-github-apps).
3. Request installation on the organization, selecting only your deploy repo. The org owner needs to review and approve the install request. [Requesting a GitHub App from your organization owner](https://docs.github.com/en/apps/using-github-apps/requesting-a-github-app-from-your-organization-owner), [Installing a GitHub App from a third party](https://docs.github.com/en/apps/using-github-apps/installing-a-github-app-from-a-third-party).
4. Store the credentials in your app repo. Set the client ID as a variable `APP_CLIENT_ID` and the private key as a secret `APP_PRIVATE_KEY`. [Using secrets in GitHub Actions](https://docs.github.com/en/actions/security-guides/using-secrets-in-github-actions), [Variables](https://docs.github.com/en/actions/learn-github-actions/variables).

**Workflow**

Now that we have a way to access another repository from the workflow we can add the following steps to the job:
- Use the [create-github-app-token](https://github.com/actions/create-github-app-token) action to get a 1 hour token.
- Use the [checkout](https://github.com/actions/checkout) action to pull the `mlops-deploy-X` repo.
- Use a yaml processor action like [yq](https://github.com/mikefarah/yq) to modify the `deployment.yaml` file.
- Commit and push the changes to github. You can use simple bash commands for this or use an action.

👉 Implement the job steps described above.

### Release Workflow (3): Cleanup

**Runner security and workflow cleanup** 

By default, self-hosted runners run workflows directly on the host, unless deployed in special environments (which we'll see below). This brings a number of security considerations to mind:
- The runner executes workflows and possibly code from an external source, so its user should have access to necessary build tools, and nothing more. Filesystem and any other access should be as restricted as possible. In this case, our runner needs Docker access so we added it to the Docker group to use docker.sock.
- Workflows execute within a workspace directory. But even with restricted filesystem access, the runner user will still have access to its home directory ~/<user>, which is read-write accessible from workflows. Depending on the user, several directories may also be available for use within the workflow. To avoid corruption, data leaks, and cross-build issues, the workflow should always include a cleanup step which at the very least cleans up any non-workspace files after build, or parts of the workspace after relevant actions (for example, ~/.ssh in case of SSH git operations). Luckily, a marketplace action exists that does some of the work for you, and it can be included between any steps that need cleanup before proceeding: https://github.com/mickem/clean-after-action

```
actions/clean-up-workspace
  jobs:
  build:
    runs-on: self-hosted
    steps:
    - uses: mickem/clean-up-action@v2
    - uses: actions/checkout@v2
    - uses: actions/cache@v4
    # ....
```

**Runner and workflow isolation**

Isolating the runner and workflows can solve many of the previous issues. The easiest and most obvious way to do this is by running workflows themselves in a Docker container, which can be specified from the workflow itself: https://docs.github.com/en/actions/how-tos/write-workflows/choose-where-workflows-run/run-jobs-in-a-container 
Be careful though, this still allows other workflows to run on the host itself, so the isolation depends on proper workflow construction. Also, depending on the type of workflow this method still needs to provide the container some access to host software or systems. For example, our workflows require Docker access, so this approach results in Docker-outside-of-Docker (DooD), where the runner mounts /var/run/docker.sock into a workflow's container so it can build its own images. The `container` keyword also allows you to specify Docker credentials for runner images from private repositories, additional volume mounts, etc. 

```
jobs:
  container-test-job:
    runs-on: ubuntu-latest
    container:
      image: node:18
      env:
        NODE_ENV: development
      ports:
        - 80
      volumes:
        - my_docker_volume:/volume_mount
      options: --cpus 1
    steps:
      - name: Check for dockerenv file
        run: (ls /.dockerenv && echo Found dockerenv) || (echo No dockerenv)
```

A slightly more isolated version of this concept is to use a build container that uses Buildah internally, eliminating the need for a host Docker access. Although existing deployments need to be modified to Buildah syntax, this option provides excellent workflow isolation at minimal infrastructure and setup cost. Buildah verbs are similar to docker, as shown in the image below to log in and push images to a Github container registry:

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

For enterprise environments, the concept can be taken further by using an external, dedicated image building service such as BuildKit. The necessary actions are provided by Docker: the example below uses `docker/setup-buildx-action` to configure the workflow to build an image on a BuildKit installation. 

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

Although this option offers optimal build isolation and security (if properly configured), it requires a lot more setup. There are a number of options to run BuildKit, although discussing them in detail is out of the scope of this session: 

- In a Docker Compose setup, buildkitd runs as a sidecar container alongside the self-hosted runner. Incoming workflows are redirected to the sidecar through Docker Compose networking, where they are executed in the isolated environment.
- If the runner is running in a Kubernetes pod (scalable!), the buildx setup step can use its Service Account to spawn a dedicated BuildKit pod and use dynamic pod tunneling through the Kubernetes API itself to communicate over gRPC to build the image in the BuildKit pod.
- More classically, both runner and BuildKit pods are already running in Kubernetes. Runners communicate with BuildKit as a Kubernetes Service, e.g., tcp://buildkitd.<namespace>.svc:1234 (authenticated with mTLS certs), or when BuildKit is configured to use its own caching mechanisms, directly over pod networking in the same namespace using kube-pod://<pod-name>. More information about these limitations and communication options is available at https://github.com/moby/buildkit/tree/master/examples/kubernetes 

The diagram below summarizes the build flows for all the discussed options: 

```mermaid
---
config:
  layout: elk
---
flowchart LR
    Workflow["Self-hosted runner"]

    DooD["1. Build Container (DooD)"]
    Buildah["2. Buildah Container"]
    BuildKit["3. BuildKit"]

    DooD ~~~ Buildah ~~~ BuildKit

    Workflow --> |container:|DooD
    Workflow --> |image:buildah|Buildah
    Workflow --> |setup-buildx-action|BuildKit

    DooD --> |docker.sock|Host["Host Docker"]
    Buildah --> Registry["Container Registry"]
    BuildKit --> |"Docker compose"|Compose["BuildKit sidecar"]
    BuildKit --> |"K8s API"|Pod["Dedicated pod"]
    BuildKit --> |"K8s service ingress"|K8s["K8s Buildkit service"]
    Compose --> Registry
    Pod --> Registry
    K8s --> Registry
```
