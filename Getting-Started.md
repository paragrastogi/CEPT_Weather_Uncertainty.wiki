<h1>Getting started</h1>

I will assume you have a Windows computer and an internet connection. You can use most of these commands in a Linux command line as well - just make sure you get Linux distros from the web instead of Windows ones! I have developed these scripts using Python 3.6.3 and Jupyter 4.3.0.

<h2>1. Installing Python</h2>

Do you already have Python 3 (any version, but preferably 3.6) installed? Great, you're winning already. Skip ahead to the next section.

If not, go to the [conda website](https://conda.io/miniconda.html) and install the 64-bit version for Python 3.6. Anaconda is just one distribution of Python (and R) - feel free to install the latest basic python from the project's [own website](https://www.python.org/downloads/windows/).

**NB:** I will use the command `conda install` to install packages below. If you would like to use the basic python distro, then you must use `pip install`. 

Open the command prompt by pressing `Windows`+`R` and typing `cmd` in the little window that appears. The command prompt is that dank black screen with a blinking cursor that all the strange computer people seem to have on their screens, shown [here](https://en.wikipedia.org/wiki/Cmd.exe) in all its glory. Your parents or professors might call it the "MS-DOS prompt". Ignore them, they are wrong.

In the command prompt, type: 

<kbd>python --version</kbd>

You should see something like this:

<kbd>Python 3.6.3 :: Anaconda, Inc.</kbd>

If you don't see this or you see an error, it could mean one of two things: you haven't installed Python or the command `python` is not in your `PATH` variable. See this <a href='https://superuser.com/questions/143119/how-to-add-python-to-the-windows-path'>helpful link</a> to resolve the latter issue.

Set up with Python? Good! Proceed to step 2.


<h2>2. Installing Python modules</h2>
<h4>AKA Command Line Superpowers</h4>

We will use the command prompt to install the modules/packages/libraries needed for this tutorial. Use the following commands, in no particular order: <ul>
<li> <kbd>conda install jupyter</kbd>
<li> <kbd>conda install numpy</kbd>
<li> <kbd>conda install scipy</kbd>
<li> <kbd>conda install pandas</kbd>
</ul>