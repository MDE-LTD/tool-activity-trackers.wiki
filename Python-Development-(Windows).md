# Environment Variables
It is best to have the key locations for Python based development added to the Windows environment.  To access the environment variables window do the following
  - Right click "My Computer" and select "Properties"
  - Click "Advanced system settings"
  - On the "Advanced" tab click the button "Environment Variables"
**User Path** variables are shown in the top pane and **System Path** variables are shown in the bottom pane.  Any values in the paths which can change are shown below using _Italics_, a typical example of this is _UserName_ which would need to be changed accordingly.

## Python 3
When installing Python 3 the launcher directory will be added to the user path by default.
The following paths should be added to the **User Path** variables for Python to work directly from the command prompt in windows
> C:\Users\\_UserName_\\AppData\Local\Programs\Python\\_PythonVersion_\

## Pip
To check if pip is installed open a command window and execute the following command
```
python -m pip --version
```
If the version and install folder for pip is not shown and error is raised pip will need to be installed.  It is worth noting that the following versions of Python will automatically install pip
  - Python 2.7.9 and above
  - Python 3.4 and above
The pip install would be available on the **User Path** providing the Python Scripts path has been added previously.

To update pip after being installed (i.e. you've just installed Python 3.7) execute the following command
```
python -m pip install --upgrade pip
```
## Pipenv
To check if pipenv is installed open a command window and execute the following command
```
python -m pipenv --version
```
If the version and install folder for pip is not shown and error is raised pip will need to be installed.  To install pipenv execute the following command
```
pip install --user pipenv
```
To update pipenv after being installed execute the following command
```
pip install --user --upgrade pipenv
```
## Environment Variables
The current "Path" environment variables (covers **User** and **System**) can be checked by opening a command prompt and executing the following command
```
echo %path%
```
## Pytest
In order to run tests from the command line (which you may want to test in your IDE also) Pytest will need to be installed.  The easiest way to install Pytest is to open a command prompt and execute the following command
```
pip install -U pytest
```

## PyCharm
The latest version of PyCharm can just be downloaded from the PyCharm website and installed.  By default this will use pip for package installs, but if pipenv is required then the pipenv folder should be added to the **User Path** variables otherwise PyCharm will ask for the location every time a new project is setup. 
> C:\Users\\_UserName_\\AppData\Roaming\Python\\_PythonVersion_\Scripts

### Virtual Environments
PyCharm will setup the virtual environment when the project is setup.  This will be setup using the selected Python version (i.e. 3.7) and it is recommended to place the venv file in the projects root directory and this can be added to the .gitignore file (.venv/) so it is ignored from Git source control.

### Pip Upgrade
If pip requires to be upgraded in Pycharm it is best to use this command:
> python -m pip install -U --force-reinstall pip

### Pip Installs
Packages can be installed using Pip in PyCharm from the interface by opening the **Settings** window from the **File** drop down menu.  Then select the Project: _ProjectName_ tab on the left of the **Settings** window and select **Project Interpreter**.  Packages can be installed to the virtual environment by clicking the + icon on the top right of the window.  This will list all available packages (with search feature) which can automatically be installed by pip.

### Building Executables
PyInstaller can be used to build an executable from Python code.  PyInstaller should be installed in the virtual environment (venv) folder for the project so it can pick up other packages which the application requires to build.  This is achieved through PyCharm as documented [here](https://github.com/NathanShanners/PDT/wiki/Development-Environments#pip-installs).

To enable PyInstaller in PyCharm complete the following steps
1. Add PyInstaller as External Tool to PyCharm
    - Open PyCharm and go to File -> Settings
    - In Settings Dialog go to Tools -> External tools and press + to add new tool
    - Enter the settings shown in the diagram on the right
        * Name : PyInstaller
        * Description : Generate a single executable
        * Program : $PyInterpreterDirectory$\pyinstaller.exe
        * Arguments : --onefile $FilePath$
        * Working Directory : $ProjectFileDir$

2. Run PyInstaller from PyCharm
    - Right click on main script in project window in PyCharm
    - From the shown context window select External tools -> PyInstaller
        * Open Command Prompt and run “pip install pyinstaller”
    - Locate built executable
        * ProjectsFolder\dist