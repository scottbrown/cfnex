# cfnex

Displays the value of an AWS CloudFormation export, without having to
install Python, install AWSCLI, or learn JMESPath.

## Usage

```bash
$ cfnex [--profile PROFILE] [--region REGION] EXPORT_NAME
```

## Example

Assuming your AWS_PROFILE and DEFAULT_AWS_REGION are already set, this command is
simple:

```bash
$ cfnex "dev:route53:domain-name"
example.com
```

If your AWS environment variables are not setup, or you want to control the
AWS configuration at runtime, you can do this:

```bash
$ cfnex --profile PROFILE --region REGION "dev:route53:domain-name"
example.com
```

## Installation

Go to the [Releases](https://github.com/scottbrown/cfnex/releases) page
and download the latest version to your computer.  Unzip/untar the
download and put the binary on your path.

There are no other system dependencies needed to run this binary.

## GitHub Actions lockfile

Every action used by the workflows is pinned to a commit in `.github/workflows/actions.lock`, and the `verify-lockfile` workflow fails if it is out of date. After adding a workflow or changing a `uses:` line, regenerate it and commit both together:

```sh
gh extension install github/gh-actions-lock
gh actions-lock
```
