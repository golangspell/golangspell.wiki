The **Quick Start** will guide you through the first steps to be up and running with **Golang Spell**.

# Installation

## Pre-reqs
* [Golang Installation](https://golang.org/doc/install)
* [Git Installation](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)

## Recommended Tool
* [Visual Studio Code](https://code.visualstudio.com/download)
* [Visual Studio Code Go Extension](https://github.com/golang/vscode-go)

## Installing **Golang Spell**:
In order to install the Golang Spell tool use the command:

`go install github.com/golangspell/golangspell@latest`

## Checking **Golang Spell** version

Let's check if the golangspell tool was properly installed with the command: 

`golangspell version`

## Add binaries to Path
If the golangspell command is not found, it can be related with missing Path.
In some operating systems (on Windows it is done automatically by the Golang installer package) it will be necessary to add the Golang's bin directory to the path of your machine. This path corresponds to:

`[YOUR GOPATH]/bin`

where [YOUR GOPATH] stands for the path of the Go path in your machine. 

**The default Go path is** 

`[YOUR USER DIRECTORY/go]`

In a Mac computer it can be appended to the file **/etc/paths**

In my case I have added this line:

`/Users/danilo/go/bin`

* After adding the path, the golangspell command will be available when you create a new terminal

## Checking **Golang Spell - Core Spell** version

The Golang Spell automatically install the Core Spell. The Spells are plugins which extend the tool capabilities with new features. The Golang Spell - Core Spell is a default Spell from the platform.

The Spell (plugin) version can be checked like this (golangspell version [Spell name]):

`golangspell version golangspell-core`

## Starting a new **Go Microservice**

The steps for creating a new Golang Microservice are:

### Create a new directory for your new Microservice 

Example: 

Unix based O.S.

`mkdir your-new-app-directory`

Windows cmd

`md your-new-app-directory`

### Enter in your new directory 

Example: 

`cd your-new-app-directory`

### Initialise the new Microservice using golangspell

Example:

`golangspell init github.com/<your-Git-account>/<your-new-app> <your-new-app>`