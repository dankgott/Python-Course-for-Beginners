# Introduction to python

Python is a high-level, general-purpose programming language created by Guido van Rossum and first released in 1991. It is known for its emphasis on code readability, employing significant indentation to define code blocks instead of brackets or keywords.

Python emphasizes code readability and aims to provide a clear and concise
 syntax, making it easier for programmers to express concepts and ideas in
 fewer lines of code compared to other programming languages. There is
 also a comprehensive library that provides a wide range of built in modules
 and functions for common programming tasks. This philosophy encourages
 the reuse of existing code and reduces the need for developers to rely
 heavily on third-party libraries for basic functionalities. Over the years,
 Python has attracted a large community of developers who contribute to its
 extensive ecosystem of third-party libraries and frameworks, further
 expanding its capabilities.
 Python is designed to be a versatile language and is widely used in web
 development, data analysis, artificial intelligence, scientific computing, and
 automation.

## What python is used for?

Python is commonly use for

- Web Development: Python is used for back-end web development, handling server-side logic, and building web applications. Frameworks like Django and Flask make this process efficient

- Data Science and Machine Learning: Python is a dominant language in this field due to libraries like NumPy, Pandas, and TensorFlow. It is used for data analysis, building predictive models, and creating AI applications

- Automation and Scripting: Python is ideal for automating repetitive tasks, such as file management, data extraction, and system administration

- Software Development: Python is used for creating desktop applications, performing software testing, and prototyping
Scientific and Numeric Computing: It is employed for a variety of mathematical and scientific tasks

- Cybersecurity: Python's ease of use and extensive libraries make it a popular choice for security professionals to build tools for penetration testing and forensic analysis

- Game Development: Python can be used for scripting game logic and creating some types of games

## Installing Python

In this section, we’ll take a look at how to install the python interpreter and
development environment.
Python has multiple versions available, such as Python 2.x and Python 3.x.
It is recommended to install the latest stable version, which is Python 3.x.
Python 2.x is no longer actively supported, and most new projects and
libraries are designed for Python 3.x.
You can install python on Windows, Mac, or linux

## How to install python on windows

Navigate to the official Python website 'www.python.org' to download the installer.

Open your web browser and navigate to the following website:
'www.python.org/downloads/window'

From the downloads page, select the ‘executable installer’ of latest stable
release.
![Python Official page](../assets/python_download_page.png)

Click to download
![Python Official page](../assets/download_python_1.png)

Once the download is complete
go to the folder and click on the executable to install python.

![Python Official page](../assets/install_python_1.png)
Make sure you select all the tick boxes for all the optional features. Click
 ‘next’.

![Python Official page](../assets/install_python_3.png)
Make sure ‘install for all users’ is selected at the top of the dialog box.
 Click ‘install’ to begin.

![Python Official page](../assets/install_python_2.png)
Click ‘disable path length limit’ to make sure Python runs smoothly on
 Windows and allow long file names.

![Python Official page](../assets/python_installed.png)
Click ‘close’ to finish the installation.
You’ll find the Python Development Environment (IDLE) and the Python
interpreter, in the Python folder on your start menu

![Python Official page](../assets/proof_install.png)

To make sure python is intalled, go to the command prompt 
![Python Official page](../assets/proof_py_installed.png)

## How to install python on MacOS

To install Python 3 with the Official Installer, open your web browser and
navigate to the following website
'www.python.org/downloads/macos'

Click download python.
![Python Official page](../assets/mac_down_-py.png)

You’ll find the package in your downloads folder. Double click on the
package to begin the installation
Run through the installation wizard. Click ‘continue’
![Python Official page](../assets/mac_install_py.png)
Once the installation is complete, you’ll find python in the applications
folder in finder, or on the launch pad.


## Choice of code editor

All along in this course, we're gonna be using vs code (Visual studio code)
the most popular code editor and it's free.

![Python Official page](../assets/vs_illustration.png)

If you want can use the python code editor IDLE (Integrated Development and Learning Environment) wich is free too and that comes with it
![Python Official page](../assets/idle_py.png)

IDLE vs Vs Code

**IDLE**

- Simplicity and Ease of Use: IDLE is a basic, user-friendly editor that comes pre-installed with Python, making it ideal for beginners.

- Interactive Shell: It provides an interactive shell for immediate execution of Python commands and testing small snippets of code.

- Limited Features: IDLE lacks advanced features like robust debugging tools, project management capabilities, and extensive customization options found in more sophisticated IDEs
.
- Best for: Learning Python basics, quick scripting, and simple code testing.

**Vs Code**

- Feature-Rich and Customizable: VS Code is a powerful and highly customizable code editor with extensive support for various programming languages, including Python.

- Extensibility: It offers a vast marketplace of extensions that add functionalities like advanced debugging, linting, version control integration (Git), and more.

- Project Management: VS Code is well-suited for managing larger projects with multiple files and dependencies.
Cross-Platform: It is available on Windows, macOS, and Linux.

- Best for: Experienced developers, complex projects, web development, and those who require a highly customized and efficient coding environment.

### Other code editor

- pycharm
- jupiter notebook
- Sublime text
- Anaconda
- etc ...

# Python basic

**Reserved Words**

Reserved words, also known as keywords, are words that have special
meaning and are reserved for specific purposes. These words cannot be
used as variable names or other identifiers because they are already used by
the language itself.
Go to the command prompt and type
```
help
```
then

```
keywords
```
and there you go

![Python Official page](../assets/keywords.png)

Those are the python reserved words

## Comments

Comments are used to provide explanatory notes or documentation within
the code. They are ignored by the Python interpreter and do not affect the
execution of the program.

Comments help explain the purpose and functionality of code. They provide
additional information for other programmers (and yourself) to understand
what the code does, how it works, and why certain decisions were made
during its implementation. Well-placed comments can significantly enhance
the clarity and readability of code.
You can add single line comments using hash #

```
# This is a single-line comment
```

Or you can add multi line comments. To do this enclose your comments in
triple quotes """

"""
 This is a multi-line comment.
 It can span across multiple lines
 and is enclosed by triple quotes.
"""

Comments also facilitate code maintenance and collaboration. When
multiple developers work on a project, comments help communication and
understanding of each other’s code. They provide a way to leave notes,
suggestions, or explanations for future modifications or bug fixes, making it
easier for developers to work together effectively.
Comments are often used to temporarily disable or comment out blocks of
code during development or debugging. This can be useful when testing
alternative code paths, isolating issues, or removing sections of code
without permanently deleting them. However, it’s important to avoid
leaving commented-out code in production codebases, as it can confuse and
clutter the codebase over time.
Many Python projects and organizations follow specific commenting
guidelines or style guides to ensure consistency across the codebase

## Time has came to write our first code
create a file name hello.py in your editor code, by the way
'.py' is python's file extention to recognize a python file and 'hello' is the file name.
Once file is created, open it and let's code! 

**Coding time**

Traditionally every python first program start by printing 'hello, world!' and in python
to print something on the screen, we use the code:
```
print('hello, world!')
``` 
Save by pressing the command key Ctrl+s and press Ctrl+j to open your vs terminal,
to run a python file you will have to make:
```
py filename.py
``` 
and press ENTER so, in our case make 
```
py hello.py
```
and you're gonna get **hello, world!** as our output.

### Summary

- Python is a high-level programming language created by Guido van
Rossum in 1991, known for its readability and concise syntax

- Python has a comprehensive library that includes built-in modules and
 functions for common programming tasks, reducing the need for third
party libraries

- Python is versatile and widely used in web development, data analysis,
 artificial intelligence, scientific computing, and automation.

- Code editors such as Visual Studio Code and Sublime Text offer
lightweight tools for editing code.

- Visual Studio Code is recommended in the book, with excellent
Python support, debugging tools, and a wide range of extensions.

-PyCharm is a powerful IDE specifically designed for Python
development, available in both free and paid versions.

- Sublime Text is a popular cross-platform code editor with support for
Python development through community-developed packages.

- IDLE is a basic Python IDE bundled with the Python installation,
suitable for beginners or lightweight development but lacking
advanced features.

- Jupyter Notebook is an open-source web-based interactive computing
environment that allows users to create and share documents called
notebooks.

- Anaconda is a popular Python distribution that comes bundled with
Jupyter Notebook.

- Reserved words are specially used in python perfom several and accurate operations

- Comments are used to provide explanatory notes or documentation within
the code and other programmers (and yourself) to understand
what the code does, how it works, and why certain decisions were made
during its implementation

#### Try code 

Take look a the 02_first_script.py and keep trying to create python file, write inside in it then run it!  