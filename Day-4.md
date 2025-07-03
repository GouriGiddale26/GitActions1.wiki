Git :--> git it a distributed version control system used to track changes in source code during software development. It allow multiple developers to work on a project simultaneously mange code history and collaboration efficiently.

GitHub :--> GitHub is a cloud based platform that hosts git repositories and provides tools for collaboration, version control and project management . It supports features like pull requests, issues, and GitHub Actions for CI/CD.

Docker :--> Docker is a platform that enables developers to package applications into containers-lightweight, portable, and self-sufficient units that include everything needed to run the application (code, runtime, libraries, etc..).

Virtualization :--> Virtualization is the process of creating virtual instances of computing resources, such as operating systems, servers, or storage, on a single physical hardware system using a hypervisor.

Container :--> A container is a lightweight, portable, and isolated environment that runs a piece of software and all its dependencies. Unlike virtual machines, containers share the host OS kernel, making them faster and more resource-efficient.

Hypervisor :--> A hypervisor (also called a virtual Machine monitor or VMM) is a software layer that enables the creation and management of virtual machines (VMs) by allocating physical resources to each VM.

name: Super-Linter

on: push

permissions: # Explicit permissions (recommended by Checkov) contents: read

jobs: super-lint: name: Lint code base runs-on: ubuntu-latest

steps:
  - name: Checkout code
    uses: actions/checkout@v2

  - name: Run Super-Linter
    uses: github/super-linter@v6
    env:
      DEFAULT_BRANCH: main
      GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}



Boot :--> Consists of the static bootloader kernel, executable & files required to boot the Linux  OS.

dev :--> Contains device files to facilitate access to every hardware device attached to the system.

etc :--> Local system configuration files Configuration files for installed applications may be saved here as well.

Home :--> Each user on the system has a subdirectory here for storage.  

lib :--> Shared library files that are required for system boot.

mnt :-->Temporary mount point for regular filesystem.

opt :--> Optional files such as third-party tools can be saved here.

sbin :--> This directory contains executables used for system administration (binary system files).

tmp :--> the operating system and programs use this directory to store temporary files.  This directory is generally cleared upon system boot and may be deleted at other times without any warning.

                                                                                                                                                                   