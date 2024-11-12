# How to run the compliance agent with plugins

In this how to we'll cover the Compliance agent, and how to run it with some policies and plugins to show what it looks like in a production system. 

## Installing prerequisites. 

In order to run and build all of the components, you'll need a few tools installed.
* [Go](https://go.dev/doc/install)
* [OPA](https://www.openpolicyagent.org/docs/latest/#running-opa)
* [GoReleaser](https://goreleaser.com/install/)

## Building a plugin

The first requirement of running the compliance agent, is setting up a plugin which we can use to fetch some data that forms part of a compliance catalog. 

For this how to, we'll use the local-ssh plugin, simply because it's the first one to exist. 

First, clone and build the local-ssh-plugin. 

```shell
git clone git@github.com:compliance-framework/plugin-local-ssh.git
pushd plugin-local-ssh
goreleaser release --clean --snapshot
popd
```

In the `plugin-local-ssh/dist/` folder you will now be able to find the appropriate plugin binary for your OS and Arch combination. 

## Building policies

The second piece we need are some policies to validate the data collected by the plugin.

To do this we'll use the policies we've created for the local-ssh plugin, and build them to a shareable bundle.

```shell
git clone git@github.com:compliance-framework/plugin-local-ssh-policies.git
pushd plugin-local-ssh-policies
make build
popd
```

In the `plugin-local-ssh-policies/dist/` directory, you will see a bundle.tar.gz file. This is our policy bundle.

## Running the agent

For the final piece of the puzzle, we'll clone and run the agent with the plugin and policies. 

```shell
git clone git@github.com:compliance-framework/agent.git
pushd agent/
go run main.go agent \
    --plugin ../plugin-local-ssh/dist/plugin-local-ssh_darwin_amd64_v1/plugin-local-ssh \
    --policy=../plugin-local-ssh-policies/dist/bundle.tar.gz
popd
```

## Wrap Up

You've now got a plugin, policies, and the agent functioning on your machine. Feel free to play around with the plugin, add some extra policies, or even build your own plugin ! 

Happy Building ! 