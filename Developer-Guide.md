# Getting Started
If you're interested in helping improve rxsm, here's some instructions to get you started quickly.
Ideally, you should use Linux for development because everything is harder on Windows, but realistically either should work. Mac is sort of a happy medium between the other two, but I can't provide support.

## Installation
Using your favourite terminal (or command prompt on Windows):

1. Clone rxsm and navigate into it `git clone https://github.com/NGnius/rxsm && cd rxsm`.

2. [Install Go's qt package](https://github.com/therecipe/qt#installation)

3. Compile rxsm for the first time. This is as easy as running `./scripts/package-linux.sh` on Linux and `./scripts/package-windows.bat`(WIP) on Windows.

4. Run rxsm by running the rxsm file created in `./rxsm/deploy/[OS PLATFORM]/`.

## Configuration
You may need to modify config.json as described in the [user guide](https://github.com/NGnius/rxsm/wiki/User-Guide#configuration). Try not to commit modifications to config.json, unless they are to add config values.

# Development
This assumes you have a basic knowledge of [Go (aka golang)](https://golang.org/). 
If not, I'd recommend reading about the language, especially it's syntax, before proceeding.

## Goals and Requirements

I have a few personal goals for features to implement, but no wide-reaching ones. 
I'd like to add thumbnail selection, importing & exporting saves, and save moving (build<->play) features. 
If you have a feature that you'd like, make an Issue and, if you've implemented it, a pull request.

I have only one requirement, that applies to anywhere related to this project:

**`Don't be a dick`**

## Structure
The structure of the project is very simple, consisting of three main files (contained in `./rxsm`):
* `rxsm.go` is the main file which loads the configuration and creates the display and save handler.
* `saver.go` contains the save handler object and functionality
* `main-display.go` contains the display object and functionality
* `startup-dialog.go` contains the startup dialog window and functionality
* `config.go` contains the config.json parser and loader
* `settings-dialog.go` contains the settings dialog window and functionality
* `versioning.go` contains the save versioning object and functionality using [go-git](https://github.com/src-d/go-git)
* `version-dialog.go` contains the versions dialog window and functionality

## Reference Material
* [Qt Widgets](https://doc.qt.io/qt-5/qtwidgets-index.html) NOTE: This is the C documentation. Go uses a similar naming scheme; to translate to the Go equivalent, capitalize the first letter of the function, and add a number at the end for overloaded functions.
* [Go-Git Reference](https://godoc.org/gopkg.in/src-d/go-git.v4)
* [Gitflow overview & tutorial](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)
* [Exmods Discord server (for any sort of help)](http://discord.exmods.org)
* [Exmods git server](https://git.exmods.org)