# Quickstart: Store Docker container images in Artifact Registry

Source: https://documentation.s3ns.fr/artifact-registry/docs/quickstarts
Last updated: 2026-12-03

Some or all of the information on this page might not apply to Cloud de Confiance by S3NS. See [Differences from Google Cloud](/artifact-registry/docs/tpc-differences) for more details.














- 





[

Home

](https://documentation.s3ns.fr/)






- 








[

Documentation

](https://documentation.s3ns.fr/docs)






- 








[

Application development

](https://documentation.s3ns.fr/docs/application-development)






- 








[

Artifact Registry

](https://documentation.s3ns.fr/artifact-registry/docs)






- 








[

Guides

](https://documentation.s3ns.fr/artifact-registry/docs/overview)

















- On this page ** 
- [ Before you begin ](#before-you-begin)
- [ Required roles ](#required-roles)

- [ Setting up a local shell ](#local-shell)

- [ Create a Docker repository ](#create)
- [ Configure authentication ](#auth)
- [ Obtain an image to push ](#get-image)
- [ Add the image to the repository ](#add-image)

- [ Tag the image with a registry name ](#tag)
- [ Push the image to Artifact Registry ](#push)

- [ Pull the image from Artifact Registry ](#pull)
- [ Clean up ](#clean-up)
- [ What's next ](#whats-next)
- 










# Store Docker container images in Artifact Registry 






Artifact Registry provides a single location for managing private packages
and Docker container images.

This quickstart shows you how to:

- Create a private Docker repository in Artifact Registry

- Set up authentication

- Push an image to the repository

- Pull the image from the repository





## Before you begin 






















- 





In the Cloud de Confiance console, on the project selector page,
select or create a Cloud de Confiance project.




Roles required to select or create a project**





- 
**Select a project**: Selecting a project doesn't require a specific
IAM role—you can select any project that you've been
granted a role on.


- 
**Create a project**: To create a project, you need the Project Creator role
(`roles/resourcemanager.projectCreator`), which contains the
`resourcemanager.projects.create` permission. [Learn how to grant
roles](/iam/docs/granting-changing-revoking-access).












[Go to project selector](https://console.cloud.s3nscloud.fr/projectselector2/home/dashboard)


















- 



Verify that
[billing is enabled](/billing/docs/how-to/verify-billing-enabled#confirm_billing_is_enabled_on_a_project) for your Cloud de Confiance project.










- 




Enable the Artifact Registry API, if it is not already enabled.






**Roles required to enable APIs**


To enable APIs, you need the `serviceusage.services.enable` permission. If you
created the project, then you likely already have this permission through the
Owner role (`roles/owner`). Otherwise, you can get this permission through the
Service Usage Admin role (`roles/serviceusage.serviceUsageAdmin`).
[Learn how to grant roles](/iam/docs/granting-changing-revoking-access).



[Enable the API](https://console.cloud.s3nscloud.fr/apis/enableflow?apiid=artifactregistry.googleapis.com&redirect=https%3A//cloud.google.com/artifact-registry/docs/docker/quickstart)












- 




Make sure that you have the following role or roles on the project:

Artifact Registry Administrator



#### Check for the roles





- 


In the Cloud de Confiance console, go to the **IAM** page.


[Go to IAM](https://console.cloud.s3nscloud.fr/projectselector/iam-admin/iam?supportedpurview=project)


- 

Select the project.



- 


In the **Principal** column, find all rows that identify you or a group that
you're included in. To learn which groups you're included in, contact your
administrator.




- 
For all rows that specify or include you, check the **Role** column to see whether
the list of roles includes the required roles.





#### Grant the roles





- 


In the Cloud de Confiance console, go to the **IAM** page.





[Go to IAM](https://console.cloud.s3nscloud.fr/projectselector/iam-admin/iam?supportedpurview=project)


- 

Select the project.



- 
Click person_add **Grant access**.


- 


In the **New principals** field, enter your user identifier.

This is typically the identifier for a user in a workforce identity pool. For details,
see [
Represent workforce pool users in IAM policies](/iam/docs/workforce-identity-federation#representing-workforce-users), or contact your administrator.





- 
Click **Select a role**, then search for the role.

- 
To grant additional roles, click add **Add
another role** and add each additional role.


- 
Click **Save**.



















## Required roles


































To get the permissions that
you need to create and manage Artifact Registry Docker repositories,

ask your administrator to grant you the
[Artifact Registry Administrator ](/iam/docs/roles-permissions/artifactregistry#artifactregistry.admin) (`roles/artifactregistry.admin`) IAM role on your project.






For more information about granting roles, see [Manage access to projects, folders, and organizations](/iam/docs/granting-changing-revoking-access).









You might also be able to get
the required permissions through [custom
roles](/iam/docs/creating-custom-roles) or other [predefined
roles](/iam/docs/roles-overview#predefined).














### Setting up a local shell

To install gcloud CLI and Docker, perform the following steps:

- 

[Install the gcloud CLI](/sdk/docs/install). To update an existing
installation, run the command `gcloud components update`.

- 

Install [Docker](https://docs.docker.com/install/linux/docker-ce/ubuntu/) if it is not already installed.

- 

Docker requires privileged access to interact with registries.
On Linux or Windows, add the user that you use to run Docker commands to
the Docker security group. This step is not required on macOS since
[Docker Desktop](https://docker-docs.uclv.cu/docker-for-mac/) runs on a
virtual machine as the root user.


[Linux](#linux) [Windows](#windows) 
More 




The Docker security group is called `docker`.
To add your username, run the following command:


```
sudo usermod -a -G docker ${ USER } 
```



The Docker security group is called `docker-users`.
To add a user from the Administrator command prompt, run the following
command:


```
net localgroup docker-users DOMAIN \ USERNAME /add
```


Where

- DOMAIN is your Windows domain.

- USERNAME is your username.




- 

Log out and log back in for group membership changes to take effect.
If you are using a virtual machine, you may need to restart the virtual
machine for membership changes to take effect.

- 

To ensure that Docker is running, run the following Docker command,
which returns the current time and date:


```
docker run --rm busybox date
```


The `--rm` flag deletes the container instance on exit.

## Create a Docker repository

Create a Docker repository to store the sample image for this quickstart.


[ Console ](#console) [ gcloud ](#gcloud) 
More 




- 

Open the **Repositories** page in the Cloud de Confiance console.



[Open the Repositories page](https://console.cloud.s3nscloud.fr/artifacts)

- 

Click add 
**Create Repository**.

- 

Specify `quickstart-docker-repo` as the repository name.

- 

Choose **Docker** as the format and **Standard** as the mode.

- 

Under **Location Type**, select **Region** and then choose the location
`u-france-east1`.

- 

Click **Create**.

The repository is added to the repository list.



- 

Run the following command to create a new Docker repository named
`quickstart-docker-repo` in the location `u-france-east1` with the
description "Docker repository".


```
gcloud artifacts repositories create quickstart-docker-repo --repository-format = docker \ 
--location = u-france-east1 --description = "Docker repository" \ 
--project = PROJECT 
```


Where PROJECT is your Cloud de Confiance by S3NS project ID.

- 

Run the following command to verify that your repository was created.


```
gcloud artifacts repositories list \ 
--project = PROJECT 
```


For more information about Artifact Registry commands, run the
command `gcloud artifacts`.



## Configure authentication

Before you can push or pull images, configure Docker to use the
Google Cloud CLI to authenticate requests to Artifact Registry.

To set up authentication to Docker repositories in the region `u-france-east1`,
run the following command:


```
gcloud config set artifacts/allow_unrecognized_registry True && gcloud auth configure-docker u-france-east1-docker.s3nsregistry.fr
```


The command updates your Docker configuration. You can now connect with
Artifact Registry in your Cloud de Confiance project to push and pull images.

For information about other authentication methods, see
[Authentication methods](/artifact-registry/docs/docker/authentication).

## Obtain an image to push

For this quickstart, you will push a sample image named
`nginx-unprivileged`.

Run the following command to pull the image.


```
docker pull docker.io/nginxinc/nginx-unprivileged:alpine
```


Image paths in Docker Hub include multiple parts. For this sample
image:

- `docker.io` is the hostname for container images stored in Docker Hub.

- `nginxinc` is the namespace or organization name.

- `nginx-unprivileged` is the image name.

- `alpine` is the image tag.

## Add the image to the repository

Before you push the Docker image to Artifact Registry, you must
tag it with the repository name.

### Tag the image with a registry name

Tagging the Docker image with a
repository name configures the `docker push` command to push the image to a specific location. For this quickstart, the host
location is `u-france-east1-docker.s3nsregistry.fr`.

Run the following command to tag the image as
`quickstart-image:tag1`:


```
docker tag docker.io/nginxinc/nginx-unprivileged:alpine \ 
u-france-east1-docker.s3nsregistry.fr/ PROJECT /quickstart-docker-repo/quickstart-image:tag1
```


Where:


- `u-france-east1` is the repository location.

- `u-france-east1-docker.s3nsregistry.fr` is the hostname for the Docker repository you created.


- PROJECT is your Cloud de Confiance by S3NS project ID. Because of how
Docker treats colons, you must replace colons (`:`) in your project ID with a forward slash (`/`). For example, if your project ID is `s3ns:my-project`, use `s3ns/my-project`.


- `quickstart-docker-repo` is the ID of the repository you created.

- `quickstart-image` is the image name you want to use in the repository. The image name can be different than the local image name. For this quickstart you will store the image directly under the repository ID `quickstart-docker-repo`.

- `tag1` is a tag you're adding to the Docker image. If you didn't specify a tag, Docker will apply the default tag `latest`.

You are now ready to push the image to the repository you created.

### Push the image to Artifact Registry

After you have configured authentication and tagged the local image, you can
push the image to the repository that you created.

To push the Docker image, run the following command:


```
docker push u-france-east1-docker.s3nsregistry.fr/ PROJECT /quickstart-docker-repo/quickstart-image:tag1
```


Replace PROJECT with your Cloud de Confiance by S3NS project ID. Because of how
Docker treats colons, you must replace colons (`:`) in your project ID with a
forward slash (`/`). For example, if your project ID is `s3ns:my-project`, use
`s3ns/my-project`.

## Pull the image from Artifact Registry

To pull the image from Artifact Registry onto your local machine, run
the following command:


```
docker pull u-france-east1-docker.s3nsregistry.fr/ PROJECT /quickstart-docker-repo/quickstart-image:tag1
```


Replace PROJECT with your Cloud de Confiance by S3NS project ID. Because of how
Docker treats colons, you must replace colons (`:`) in your project ID with a
forward slash (`/`). For example, if your project ID is `s3ns:my-project`, use
`s3ns/my-project`.


```
latest: Pulling from [PROJECT-ID]/quickstart-image:tag1
Digest: sha256:70c42...
Status: Image is up to date for u-france-east1-docker.s3nsregistry.fr/ PROJECT /quickstart-docker-repo/quickstart-image:tag1
```







## Clean up





To avoid incurring charges to your Cloud de Confiance account for
the resources used on this page, follow these steps.






Before you remove the repository, ensure that any images you want to keep
are available in another location.

To delete the repository:


[ Console ](#console) [ gcloud ](#gcloud) 
More 




- 

Open the **Repositories** page in the Cloud de Confiance console.



[Open the Repositories page](https://console.cloud.s3nscloud.fr/artifacts)

- 

In the repository list, select the `quickstart-docker-repo` repository.

- 

Click **Delete**.




To delete the `quickstart-docker-repo` repository, run the following
command:


```
gcloud artifacts repositories delete quickstart-docker-repo --location = u-france-east1
```








## What's next



- [Learn more about working with container images](/artifact-registry/docs/docker).

- [Learn more about Docker](https://docs.docker.com/get-started/).

- Read our resources about [DevOps](https://documentation.s3ns.fr/devops/) and explore the
[DevOps Research and Assessment (DORA)](https://dora.dev/) research program.