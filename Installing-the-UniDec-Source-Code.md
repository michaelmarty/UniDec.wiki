# Why do it?

Many people are happy with just running UniDec as a compiled software package with fixed features. However, you may want to modify some of the settings, build onto it, or develop new workflows with the UniDec code. For example, you can script your UniDec deconvolution with Python scripts to rapidly analyze a large amount of data and collect it into custom figures.

# How to install the source code

I will walk through source code installation with Windows, because that is what most people use. The same principles apply to Mac and Linux systems, but you need to do some additional compiling of the binaries.

## Install Python 3

Download the Python installer from this website: [https://www.python.org/downloads/windows/](https://www.python.org/downloads/windows/). I'd recommend getting the latest stable release of Python 3. The key is to download the **Windows x86-64 executable installer**.

As soon as you launch the installer, **check the button for "Add Python to PATH"**. This will make it easier to install the required libraries by command line.

Then, click **Customize Installation**. The optional features should stay the same; just make sure pip is checked. Under advanced options, I recommend checking "Install for all users", "Add Python to environment variables", "Precompile standard library". I also recommend installing it to a folder outside the default AppData folder. I usually install mine to C:\Python38 (or whatever the version number is, such as 37 or 36). Click install and follow along.

## Install the supporting libraries

Now that Python is installed, you need to install the libraries that UniDec needs to run on. First, you need to find the pip.exe file. It should be in C:\Python38\Scripts. The easiest thing is to access this through the command line. 

If you hit the windows key and type cmd.exe, it will bring up a command prompt. Type:

`where pip`

It should show something like "C:\Python38\Scripts". If it can't find it, hit the windows key and type "Edit the System Environment Variables". It will open the System Properties window under the advanced tab. You will then want to click "Environment Variables". Under System Variables, edit the Path variable. Add both the C:\Python38 and the C:\Python38\Scripts folders to the Path. Hit ok and ok to close both windows.

Now, relaunch the cmd.exe. You will need to relaunch the cmd to update the path. If it doesn't work, close out and reopen it again. Try the `where pip` command again. 