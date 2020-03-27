The **Quick Start** will guide you through the first steps to be up and running with **Golang Spell**.

# Installation

## Pre-reqs
* [Golang Installation](https://golang.org/doc/install)
* [Git Installation](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)

## Recommended Tool
* [Visual Studio Code](https://code.visualstudio.com/download)
* [Visual Studio Code Go Extension](https://github.com/Microsoft/vscode-go.git)

## Installing **Golang Spell**:
In order to install the Golang Spell tool use the command:

`go get github.com/danilovalente/golangspell`

## Add binaries to Path
In some operating systems (on Windows it is done automatically by the Golang installer package) it will be necessary to add the Golang's bin directory to the path of your machine. This path corresponds to:

`[YOUR GOPATH]/bin`

where [YOUR GOPATH] stands for the path of the Go path in your machine. 

**The default Go path is** 

`[YOUR USER DIRECTORY/go]`

In a Mac computer it can be appended to the file **/etc/paths**

In my case I have added this line:

`/Users/danilo/go/bin`

## Checking **Golang Spell** version:

`golangspell version`



