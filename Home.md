# Secrets Management
  This command line tool enables you to get secrets from the followings:
   * [AWS Secret Manager](https://aws.amazon.com/secrets-manager/)
   * [AZURE Key Vault](https://azure.microsoft.com/en-au/services/key-vault/)

More on the Datadog secret management can be found in [Here](https://docs.datadoghq.com/agent/guide/secrets-management/?tab=linux)

This tool is written in Go(Golang)
More on Go can be found in below links:

* [Go download and install](https://golang.org/doc/install)

* [Go compile and install an application](https://golang.org/doc/tutorial/compile-install)

* [Go GOOS and GOARCH reference gist](https://gist.github.com/asukakenji/f15ba7e588ac42795f421b48b8aede63)

You can run the backendCommand depending on which cloud provider you use as below:

Once you have the code compiled you should have an exe file generated with the name **secretBackendCommand.exe**.

You need to make sure the Datadog-Agent have permission to execute the secretBackendCommand.exe file.

The secretBackendCommand expects the following arguments to be passed in for a proper execution.
* Azure
* * ``secretbackendCommand azure YOUR_SECRET_NAME``
* AWS
* * ``secretbackendCommand aws YOUR_SECRET_NAME AWS_REGION``

***

How to:
* Compile the code? 
* 1.  git clone the repository
* 2. make sure the git environments are set for the dest os
* 3. run "go build src/secretBackendCommand.go" within secretmanager folder

* Set permissions to access the secrets by the command?
* * [AWS](https://docs.aws.amazon.com/sdk-for-go/v1/developer-guide/configuring-sdk.html#:~:text=Specifying%20Credentials,Amazon%20EC2%20instance.) 
* * [Azure](https://devblogs.microsoft.com/azure-sdk/authentication-and-the-azure-sdk/)

* Add backendCommand arguments to the Datadog agent?
* * you can the arguments in the secret_backend_arguments section of datadog.yaml file

***

Questions:
* Does it need the host and secrets be under same region or VPS?
* * not necessarily, credentials can be set to access secrets from anywhere outside the VPS
* What platforms I can run the backendCommand?
* * Go can run on many platforms including but not limited to Windows, Linux, Mac Os.... [Link](https://go.dev/doc/install/source#:~:text=The%20compilers%20can%20target%20the%20AIX%2C%20Android%2C%20DragonFly%20BSD%2C%20FreeBSD%2C%20Illumos%2C%20Linux%2C%20macOS/iOS%20(Darwin)%2C%20NetBSD%2C%20OpenBSD%2C%20Plan%209%2C%20Solaris%2C%20and%20Windows%20operating%20systems%20(although%20not%20all%20operating%20systems%20support%20all%20architectures).)

***

Troubleshooting: 
* Getting permission errors from Datadog agent
* * You need to make sure the Datadog agent is the **OWNER** of the secretBackendCommand and is the **ONLY** one with read and execution permissions on the file.
* * * Windows:
* * * * Right click on the file and go to properties -> security -> advanced . Make sure **ddagentuser** user is the only account has access to the file (system account and Administrator group can also have permission)
* * * Linux:
* * * * run the following commands after changing the SECRETBACKEND_FILENAME accordingly.
* * * * > CHMOD dd-agent SECRETBACKEND_FILENAME
* * * * > CHMOD 700 SECRETBACKEND_FILENAME  