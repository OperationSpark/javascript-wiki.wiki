**Table of Contents**

- [Code & Quiz](#user-content-code-and-quiz)
- [What Is This Thing And How Do I Stop It?](#user-content-what-is-this-thing-and-how-do-i-stop-it)
 - [The Original Handshake](#user-content-the-original-handshake)
 - [A Program That Runs Programs](#user-content-a-program-that-runs-programs)
 - [The Programs the Program Runs](#user-content-the-programs-the-program-runs)
 - [Nomenclature](#user-content-nomenclature)
 - [Textual Interface](#user-content-textual-interface)
 - [The Prompt](#user-content-the-prompt)
 - [You Are Here](#user-content-you-are-here)
 - [Bash](#user-content-bash)
- [The Executioner](#user-content-the-executioner)
 - [Executing a Command](#user-content-executing-commands)
 - [Arguments](#user-content-arguments)
 - [Flags](#user-content-flags)
 - [Command Not Found](#user-content-command-not-found)
- [Practical Stuff](#user-content-practical-stuff)
 - [Cursor Movement](#user-content-cursor-movement)
 - [Fixing Mistakes](#user-content-fixing-mistakes)
 - [Killing a Process](#user-content-killing-a-process)
 - [Navigating the Filesystem](#user-content-navigating-the-filesystem)
 - [Command History](#user-content-command-history)
- [Superpowers](#user-content-superpowers)
- [Become a Superuser](#user-content-become-a-superuser)
- [Finding the Terminal](#user-content-finding-the-terminal)
 - [Opening a Terminal on Cloud9](#user-content-opening-a-terminal-on-cloud9)
 - [Opening a Terminal on Mac OS X](#user-content-opening-a-terminal-on-mac-os-x)
 - [Opening a Terminal on Windows](#user-content-opening-a-terminal-on-windows)
- [Finding Help](#user-content-finding-help)
- [More Learning Resources](#user-content-more-learning-resources)

***

## Code and Quiz

<a href="https://github.com/OperationSpark/the-command-line/blob/master/README.md" target="_blank"><img src="https://raw.githubusercontent.com/OperationSpark/javascript-wiki/master/images/btn-code.png" alt="Code a little"></a>

<a href="https://docs.google.com/forms/d/1_yuHa0c_OrihZDXik5iTbchmQYd7ylAycq2M5yuLZdE/viewform?usp=send_form" target="_blank"><img src="https://raw.githubusercontent.com/OperationSpark/javascript-wiki/master/images/btn-quiz.png" alt="Take the quiz"></a>

---
## What Is This Thing And How Do I Stop It?

### The Original Handshake

<a href="http://en.wikipedia.org/wiki/Command-line_interface" target="_blank">The command-line interface</a> is a powerful text-only tool for interacting with computers, and until the advent of <a href="http://en.wikipedia.org/wiki/Graphical_user_interface" target="_blank">GUI (Graphical User Interface)</a> based operating systems, like Windows or Mac OS, the command-line was the primary tool for controlling computers.

### A Program That Runs Programs

What is the command-line?  The command-line itself is essentially a program, a command interpreter, that on our behalf, executes other programs, often called `jobs`.  The executable program run by the command-line can be a utility or a server of some sort, or any number of applications.

An operation system is comprised of two main parts: The first main part is the _kernel_, responsible for allocation of machine resources to the system programs.  System resources include like memory, disk space, and CPU cycles.  The second part are the _system programs_, which includes drivers, applications, shells, and any other file.

Falling into the second main part of an operating system, the command-line belongs to the _system programs_.

### The Programs the Program Runs

Bash executes commands that are software applications of some sort.  They are sometimes called jobs, programs, applications, services, or executables.  Bash commands are applications written in the bash programming language, often called bash scripts.  Many programs, despite their authoring language or executable, can be run from within a Bash terminal.  For example, you can run a Node.js script or Python REPL from Bash.

The operating system we'll be using through Cloud9 is called Linux, written by a bad-ass named Linus Torvalds.  Many of the commands that come packaged with a Linux distribution are in fact GNU software, and not written by Mr Torvalds.  <a href="http://en.wikipedia.org/wiki/GNU" target="_blank">GNU is a cool project initiated by Richard Stallman in 1983</a>.

There are many handy built-in commands that will help you in productivity, and in fact, you can even write your own!

### Nomenclature

People often use the terms _terminal_, _shell_, and sometimes _prompt_ or _command prompt_, to mean, _the command-line interface_.  These terms are synonyms, so if you hear or read, _go to the prompt_, or, _open a shell_, that is to say, go to your terminal.

### Textual Interface

The command-line is a textual interface, meaning it only deals with text input and displays text output.  It's as simple as that: no graphics.  In fact, on all GUI operating systems, like Mac OS X or Windows, the terminal is actually a terminal emulator, that is, a GUI application designed to look and act like the terminals that ran on older systems without graphics processors.

### The Prompt

On a Linux operating system, when you launch a terminal, you are often greeted by an _issue_ message, identifying the version of Linux and perhaps the type of device you're using.  You'll then be presented with a prompt, often comprised of some information, a prompt symbol, then a cursor at which you can type text to enter and execute commands.

The prompt symbol will often be a `$` or `#` or sometimes a `>` character.  The prompt character can be configured, so that's why you sometimes see a variation.

On Cloud9, the bash terminal will print:

1. The name of the user with which you've logged in to the system
2. Next, an `@` symbol, then a domain name.
3. Finally, following the username and domain name is the directory path in which you are currently situated.  

The following image ends with even more information `(master)`, which is the git branch in which we're working.  Notice also in this image from the Cloud9 workspace, the cursor is currently _black_, and this signifies the terminal has the focus.

<img src="https://raw.githubusercontent.com/OperationSpark/javascript-wiki/master/images/bash-prompt.png" alt="Code a little">

> **TIP:** In Cloud9, you must always _click_ the terminal window-pane to give it the _focus_.  If the terminal does _not_ have the focus, the terminal cursor will be a non-filled outlined retangle, and not filled-in with the color black.

> When we say _focus_, we're talking about applications who's elements can receive the focus of input or control: sometimes you can _tab_ through focus, like on a web-form, and often times you can also _click-in_ to the element to give it the focus.  It can be a bit confusing in Cloud9 to remember to give the terminal focus, because when you're editing code, the text-editor has the focus, and often you'll need to switch between the two panes in the IDE.

## You Are Here

One thing that seems to confused newbies is the fact that when using a terminal, you're always executing your commands from _somewhere on the file system_.

The idea that you're _inside a directory_ can be a source of confusion, probably because we're so use the the GUI version of _seeing_ the filesystem with folders and files, and we may not be use to the text representation of the filesystem as presented to us in the terminal.

Try to get use to the concept that as you're executing commands, you're executing them from within whatever directory you are currently situated.

Sometimes, you might need to move to another directory to execute a command that needs access to files expected to be in the `present working directory`.  To this end, navigating the filesystem on the command-line will be something you do often, and you'll see some examples of doing so, shorty.

On Linux distributions, by default, when you start a terminal, you'll start in the user's home directory.

As mentioned, by default, the prompt should show you the path to where you are in the filesystem.  In the image below, you'll see in blue, the file path stated in the prompt, it reads `~/workspace`.

<img src="https://raw.githubusercontent.com/OperationSpark/javascript-wiki/master/images/bash-prompt.png" alt="Code a little">

The `~` symbol is a shorthand for the user's home directory.  On Linux, the home directory for a particular user shares the user's username, so if your user name is `jfraboni`, the full path to your home directory will be `/Users/jfraboni`.  That's alot to type, so thus the shorthand on Linux, `~`.

## Bash

There are many types of command interpreters, and the one we'll be dealing with is _bash_ running on a Unix-like system.  Bash stands for <a href="http://en.wikipedia.org/wiki/Bash_%28Unix_shell%29" target="_black">_Bourne Again Shell_</a>, a play on the fact that it is a superlative version of an older command interpreter named for and written by a guy named Bourne.

**TIP:** If you want to know which command interpreter you're running, type the following command at the prompt:
    
    myuser@myproject:~/workspace (master) $ echo $0
    bash
    
This will expand and return the name of the shell you're using or path to the executable of the shell.

## The Executioner

### Executing Commands

We execute commands on the computer by inputting the name of the command, like `ls` or `pwd`, sometimes accompanied by one or more arguments, then pressing the `Return/Enter` key.

If we're adding arguments and or flags, we must put a space between each discrete eletment of the command, that is, a space after the command name, a space between arguments, and a space between flags and their inputs, if any.

The `ls` command stands for _list services_, and will print a list of all files and sub-directories within the current directory.  The `pwd` command stands for _present working directory_, which prints the path to your current directory.  Both `ls` and `pwd` are examples of commands that can be executed without arguments.

    $ find / -name foo

In example above, the command is `find` (a command to search the filesystem for files), and we're passing in the first argument of `/` (which here means _start the search from the root directory_), then we're passing the `-name` flag with a value of `foo` (which specifies the name on which to perform the search for files, and so in this case, we're asking to search for files named `foo`).

### Arguments

Command-line arguments are values or information we pass to a command.  The command can be written to either expect arguments or optionally handle them.

The `list services` command optionally takes a path to a directory for which you want to list all contents, services.

Running the command like so:

    $ ls
    
...lists the services in the present directory.  Running the command with an optional path as an argument, like so:

    $ ls path/to/some/directory
    
...lists all of the services in the directory at `path/to/some/directory`.

### Flags

Commands can optionally handle flags.  Denoted by the `-` prefix on a letter or word, flags can behave like switches: if passed, the switch is on, if not off, etc.  Again, the `ls` command can be executed with the `-a` flag, which means, include any _hidden_ files:

```
jfraboni@shoutout:~/workspace (master) $ ls -a
./   .bowerrc  .git/       README.md   config.xml   hooks/         package.json  plugins/  www/
../  .c9/      .gitignore  bower.json  gulpfile.js  ionic.project  platforms/    scss/
```

`ls` can be executed with the `-l` flag, meaning, show the long form, and will provide extra information on each file, such as permissions, the owner of the file, last edited date.  Here's the details of a typical project:

```
jfraboni@shoutout:~/workspace (master) $ ls -l
total 44
-rw-rw-r-- 1 ubuntu ubuntu  207 Dec  5 16:59 README.md
-rw-rw-r-- 1 ubuntu ubuntu  123 Dec  5 16:59 bower.json
-rw-rw-r-- 1 ubuntu ubuntu  804 Dec  5 16:59 config.xml
-rw-rw-r-- 1 ubuntu ubuntu 1353 Dec  5 16:59 gulpfile.js
drwxrwxr-x 3 ubuntu ubuntu 4096 Dec  5 16:59 hooks/
-rw-rw-r-- 1 ubuntu ubuntu   40 Dec  5 16:59 ionic.project
-rw-rw-r-- 1 ubuntu ubuntu  360 Dec  5 16:59 package.json
drwxrwxr-x 4 ubuntu ubuntu 4096 Dec  5 16:59 platforms/
drwxrwxr-x 5 ubuntu ubuntu 4096 Dec  5 16:59 plugins/
drwxrwxr-x 2 ubuntu ubuntu 4096 Dec  5 16:59 scss/
drwxrwxr-x 8 ubuntu ubuntu 4096 Dec  9 00:34 www/
```

Some flags can accept values, and as such, are like _named_ arguments, like we saw with the `find` command:

    $ find / -name foo

Here' `-name` takes the value `foo`.

Flags don't have to be in any particular order, and single letter flags can be compressed together, like `-rf`, which might mean, _recursive_ and _force_.

### Command Not Found

If the command we're trying to execute is installed on the system, the command-line interpreter will find the application responsible for handling this command, execute it, passing to the application any arguments or flags we've provided.  If the command is not install, the terminal will report by saying:

    myuser@myproject:~/workspace (master) $ opsparkrocks
    bash: opsparkrocks: command not found
    myuser@myproject:~/workspace (master) $ 

**TIP:** Remember, to execute a command, you first type the command, then you MUST press the Return/Enter key - this gives you the chance to check your typing!

## Practical Stuff

## Cursor Movement

| Command | | Action |
| :--- | --- | :--- |
| `left-arrow` | : | Goes left, one character at a time |
| `right-arrow` | : | Goes right, one character at a time |
| `control-a` | : | Goes to the beginning of the line |
| `control-e` | : | Goes to the end of the line |
| `control-xx` | : | Toggle between start of line and current cursor position |

### Fixing Mistakes

Nobody is a great typer, that's why it's not an Olympic sport - you'll make mistakes at the command-line often.

Getting use to correcting yourself quickly should be one of the first things you learn:

On a Mac, using the `control` modifier key, we have access to several shortcuts to improve our command-line input:

| Command | | Action |
| :--- | --- | :--- |
| `delete` | : | Erase one character at a time |
| `control-w` | : | Erase one word at at time |
| `control-u` | : | Erase the whole line from the cursor to the prompt |
| `control-d` | : | Erase the next character forward |
| `control-h` | : | Erase the previous character forward, same as `delete` |
| `control-k` | : | Erase to the end of the line |
| `control-y` | : | Paste the last deleted character, word or line |

### Killing a Process

We use the terms _process_, _job_, _service_, _command_ and _application_ interchangeably - they mean, the program that runs when we execute a command.

You'll often need to kill a service or process that is running, maybe because you've launched it prematurely, launched the wrong command, it's time to shutdown a server, or the process is taking too long.

To kill a process on Linux, we can ask the operating system to send our process the TERM signal by typing `control-c`.  Here's a list of other handy kill type signals:

| Command | | Action |
| :--- | --- | :--- |
| `control-c` | : | Kills any running process |
| `control-z` | : | Suspends any program |
| `fg` | : | Foreground, will resume a suspending program |

### Navigating the Filesystem

As mentined above, when starting a terminal, by default you'll be in the user's home directory.  But you'll never stay on one place; you'll need to shuttle around the filesystem to get your work done.  To navigate on the filesystem, you'll be using the `cd` command, which stands for _change directory_.

`cd` is a command that requires an argument, which must be the path to directory to which you want to change.

   cd ~/workspace

Executing the above sequence will bring the user to the `Users/myuser/workspace` directory.

You can up one directory by passing `..` to the cd directory:

    jfraboni@shoutout:~/workspace (master) $ cd ..
    jfraboni@shoutout:~ $

After execuing `cd ..`, we can see we're now in the home (`~`) directory, and git branch notice, `(master)`, has been removed from the prompt because there's not git repository in the home directory.

`cd -` will take us back to the previous directory.

```
jfraboni@shoutout:~ $ cd -
/home/ubuntu/workspace
jfraboni@shoutout:~/workspace (master) $ 
```

In this case on Cloud9, the ubuntu directory represents the home directory, as each Cloud9 workspace is spooled-up with it's own home directory, and a user can have multiple workspaces.

### Command History

You can see the history of the commands you've executed by using the up and down arrow keys.  Doing so will cycle backwards and forwards through the history of your work, and this is handy for re-executing commands you'll use often, or, if you make a mistake and want to correct and run the command again.

| Command | | Action |
| :--- | --- | :--- |
| `up-arrow` | : | Shows the previous command executed |
| `down-arrow` | : | Shows the next command executed, if any |
| `control-p` | : | Shows the previous command executed |
| `control-n` | : | Shows the next command executed, if any |

## Superpowers

The terminal still offers the most powerful way to interact with Unix-like Systems.  As you become proficient as a developer, you will find yourself using the command-line more and more to assist in your work, so it's best to get use to it at the outset.  In no time, you'll be controlling your computer like a pro.

While it may seem like clicking buttons or selecting menu options with your mouse is a more effective way of interacting with computers, for many reasons, the command-line is still offers more control.

Some reasons this is true are:

1. Firstly, using a mouse slows you down - you have to take your hand off the keyboard, grab the mouse, and start looking for UI elements that match your needs, and this breaks your focus, taking you away from your active, creative and productive thought stream.

2. Secondly, some commands available to you in a shell outstrip the features of the GUI equivalent.

3. Finally, you can quickly write powerful shell scripts, programs that run in the shell interpreter, that can perform some dazzling computation.

## Become a Superuser

Learning to use the command-line effectively can seem daunting when you're new at it.  All these phrases you type into this black window, some take input, how does anyone get good at this?  I find the best way to learn is to have a reason to learn, and you'll certainly have that reason as you progress in learning to write apps.

Here's some places to start:

<a href="https://github.com/OperationSpark/the-command-line/blob/master/README.md" target="_blank"><img src="https://raw.githubusercontent.com/OperationSpark/javascript-wiki/master/images/btn-code.png" alt="Code a little"></a>

<a href="https://docs.google.com/forms/d/1_yuHa0c_OrihZDXik5iTbchmQYd7ylAycq2M5yuLZdE/viewform?usp=send_form" target="_blank"><img src="https://raw.githubusercontent.com/OperationSpark/javascript-wiki/master/images/btn-quiz.png" alt="Take the quiz"></a>

---

## Finding The Terminal

### Opening a Terminal On Cloud9

On Cloud9, the terminal is usually open by default, and located in a tab of the Console View, usually positioned at the bottom of the screen slightly to the right-side.  The command-line tab will say "bash", followed by your username.  Your Cloud9 color configuration may be different from these screenshots, but here's an image showing the bash terminal on Cloud9:

<img src="https://raw.githubusercontent.com/OperationSpark/javascript-wiki/master/images/c9-console.png" alt="Code a little">


If you cannot see the Console View, try selecting from the Cloud9 menu bar `View > Console`.  Check out this screen shot:

<img src="https://raw.githubusercontent.com/OperationSpark/javascript-wiki/master/images/c9-open-console-view.png" alt="Code a little">

If the Console _is_ open, but your command-line was closed (you can close tabs in the Console View by clicking the "`x`" on each tab, and sometimes this confuses newbies), select the "`+`" sign to the right of the last open tab on the Console, then select `New Terminal`.  Here's another screenshot:

<img src="https://raw.githubusercontent.com/OperationSpark/javascript-wiki/master/images/c9-open-new-terminal.png" alt="Code a little">

### Opening a Terminal on Mac OS X

On Mac OS X, open spotlight with the keystrokes, Command-Space, then start typing "Terminal".  The Terminal program will show up in the dialogue box and you can simply select it and hit return - this will launch the terminal.

We highly suggest installing <a href="http://www.iterm2.com/" target="_blank">iTerm2</a> - it's a great terminal program with more advanced features than the stock terminal that comes with OS X.

### Opening a Terminal on Windows

On Windows, press the Windows button, then type `cmd` into the prompt dialogue, then hit return, this will launch the terminal on Windows.  The commands on Windows are often different from Unix-like systems, so keep that in mind.  If commands we discuss are not found on Windows, you can Google for solutions to installing <a href="http://gnuwin32.sourceforge.net/" target="_blank">GNU</a> equivalent for Windows.  Even if you're working on a Windows machine, the exercise above is meant to be completed in Cloud9, which uses an Ubuntu operating system, which is a Linux distribution, and by default uses a `bash` terminal.

---
## Finding Help

Google is the best resource here: just Google:

    Linux find

...and you'll come across a good deal of tutorials on the bash command with which you need assistance.  Here above, we're searching on the keyword _Linux_, because we want to learn something about a command on the Lixux operating system, plus the keyword _find_, because we want info on the find command.

There's also built in support for many commands:  Many offer help if you pass the `-h` or `-help` flag.  Try either, the command might not be configured for one, but the other.  For example, try:

    jfraboni@shoutout:~/workspace (master) $ find -help

Many built-in GNU commands have `man` pages, short for _manual_, but it seems like everyone one that wrote a man page is dead, and no one living can ascertain what they meant in the manual page - all that to say, I don't really recommend them for newcomers; Googling will yield better help.

## More Learning Resources

One of the most powerful features of the Internet is that others have shared their knowledge, so instead of re-inventing the wheel on this one, I'd like to shout out to Zed A. Shaw, who took the time to write and share an excellent primer on, among other topics, learning the command-line, and so I highly recommend going through these lessons:

<a href="http://cli.learncodethehardway.org/book/" target="_blank">Command-line Lessons</a>

&copy; 2014-2015 Operation Spark