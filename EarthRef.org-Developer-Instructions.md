## Introduction

The EarthRef.org Online Application is an open source project at GitHub. It is a [Meteor](http://meteor.com) application deployed with [Codeship](https://codeship.com/projects/67524) to [Modulus](http://modulus.io) with a MongoDB database at [Compose](http://compose.io).

These instructions are intended for a developer who will contribute to the [earthref.org](https://github.com/earthref/earthref.org) repository. To simply browse the code, one can [view it](https://github.com/earthref/earthref.org/tree/master) on GitHub or [download it](https://github.com/earthref/earthref.org/archive/master.zip) as a zip file.

## Retrieve the EarthRef.org Online Application

* [Create a GitHub account](https://github.com/join), if you do not already have one.
* Fork the [earthref.org](https://github.com/earthref/earthref.org) repository into your GitHub account.
* [Download and install SourceTree](http://www.sourcetreeapp.com/) for local Git version control since it includes support for the [Git Flow](http://danielkummer.github.io/git-flow-cheatsheet/) branching model. The software is free to use, but requires free registration with a valid email for continued use.
* Clone the earthref.org repository to a local working directory on your machine by adding your GitHub account to SourceTree.
 * On Windows you click on File -> Clone/New -> Clone Repository Tab -> Globe Button -> Edit Accounts -> Add -> Choose GitHub as the Hosting Service -> Enter your GitHub credentials -> OK -> Select earthref.org -> OK -> Set the Destination Path -> Clone. If you have already added your GitHub account to SourceTree, you may simply be able to select the earthref.org repository and clone it.
 * On Mac OS you click on File -> New/Clone -> Gear Icon -> Settings -> Add Account -> Choose GitHub as the Host -> Enter your GitHub credentials -> OK -> Close -> Remote -> Clone next to earthref.org -> Set the Destination Path -> Clone. If you have already added your GitHub account to SourceTree, you may simply be able to select the earthref.org repository and clone it.
* Install [Sublime Text](http://www.sublimetext.com/).
* Create a project in Sublime Text. Click on Project -> Add Folder to Project -> Select the Destination Path.
* Save the project in Sublime Text. Click on Project -> Save Project As -> Select the parent directory of the Destination Path for the GitHub repository -> Type a project name (e.g. "earthref.org.sublime-project") -> Save.
* Install [Meteor](http://meteor.com).
* Create a new Build System in Sublime Text. Click on Tools -> Build System -> New Build System -> Replace the contents of the file with the JSON below -> Save the file as "Meteor EarthRef.org.sublime-build".
```
{
  "working_dir": "${project_path:${folder}}/earthref.org",
  "shell_cmd": "pkill node; find . -name '*.js' -not -path './.meteor/*' -exec sh -c 'js-beautify -r -s 2 -m 2 -j true \"{}\"' \\; ; meteor"
}
```

## Contribute to the earthref.org Repository


## Style Guide

https://github.com/meteor/meteor/wiki/Meteor-Style-Guide