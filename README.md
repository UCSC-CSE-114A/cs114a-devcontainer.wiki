# CSE 114A Dev Container

A repository for a VS Code Development Container for implementing UCSC CSE 114A programming assignments.
For some general info on making your own devcontainers see here: https://benmatselby.dev/post/vscode-dev-containers/
## Prerequisites 

Make sure [VS Code](https://code.visualstudio.com/Download) and [Docker](https://docs.docker.com/get-docker/) are installed and running

## Quick start: How to use
The main purpose of a devcontainer is to have a simple way of getting a usable
and predictable development environment regardless of the underlying operating
system.  The devcontainer configuration is part of each CSE114A assignment.

1. In VS Code, select `File -> Open Folder` and navigate to the folder containing your cloned CSE114A assignment. Alternatively, you can use VS Code to clone your assignment repo by selecting `Clone Git Repository` in a new VS Code window.
2. Click on 'Yes I trust the authors' at the popup (if it appears).
3. You should get a popup that says: "Folder contains a Dev Container configuration file." Click `Reopen in Container`.
5. Wait while Docker downloads builds the devcontainer.  This could take a while, and might benefit from a good internet connection.
6. Once the container is built, try opening a terminal on your devcontainer by selecting `Terminal -> New Terminal`. The prompt will probably read something like `vscode ➜ ~ $`.

## Troubleshooting (Local Devcontainer)
### Devcontainer fails to start 
Some versions of the VSCode extension *Remote - Containers* have a bug that interrupts automatic installation scripts.  Make sure you are 
using the latest version.

### Docker needs `root` or `sudo` permission to start
Most of Linux installation of Docker uses rootful mode. Please follow the instructions in [https://docs.docker.com/engine/install/linux-postinstall/](https://docs.docker.com/engine/install/linux-postinstall/) to enable managing docker for non-root users.

### `You are not the owner of '/workspaces/.../'. Aborting to protect file permissions.`
You may receive this error message while attempting to compile in devcontainer running on Windows platform, due to the incompatible access control scheme used by Windows and Linux. To solve this issue, run the following command **within the devcontainer**, **under the directory of `/workspaces`**

```sh
sudo chown -R $USER:$USER ./*
```

### `ExitFailure (-9) (THIS MAY INDICATE OUT OF MEMORY).`
This probably means that your docker container does not have enough memory allocated to build the Haskell dependencies.  GHC is known to be a memory hog!  You will probably have better luck by increasing the maximum memory Docker is permitted to use by going to Preferences -> Resources and increasing the Memory slider to at least 4GB. 

If your machine has <= 8GB in physical memory, you might be able to get by with less by repeatedly re-running the failed `stack install ...` command until all the packages manage to install.  See [this SO post](https://stackoverflow.com/questions/56496852/problem-building-a-docker-container-with-haskell-stack-how-can-i-ensure-that-ha) for inspiration.

### Apple M1 
Since the devcontainer is an x86_64 image, there are some potential issues getting it to run on the new Apple M1 CPU.  The best advice at the moment is to try installing Rosetta 2 to emulate the x86_64 architecture when running the devcontainer. 
Run this to install Rosetta. 
```softwareupdate --install-rosetta```
Then download and install [Docker for Mac](https://docs.docker.com/desktop/mac/install/).  
Next, open the (potentially hidden) directory `cs114a-devcontainer-<version>/.devcontainer` and edit `Dockerfile`.
Change 
```FROM haskell:${VARIANT}```
to
```FROM --platform=linux/amd64 haskell:${VARIANT}```

This tells Docker to run the image under emulation (via Rosetta).

## Troubleshooting (Codespaces)
### `withBinaryFile: resource exhausted (No space left on device)`
When the Codespaces just being created, it still needs some time to get more storage spaces. Therefore, if you attempt to run `make` command right after the Codespaces has been created, it may show this error.
To resolve the issue, remove the `stack.yaml.lock` file and retry the `make` command.
In the future, when you start a new Codespaces, give it one minute before running any `make` commands, because Codespaces needs to set up storage.