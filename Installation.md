# For the user

## Installing R
Install [R](https://cran.r-project.org/bin/windows/base/R-4.0.2-win.exe) **version 4** on your system and make sure its callable from your command line. To check if this is already available open command prompt in windows and run the following command:

```
Rscript
```
You should see a menu and no errors if R is callable. If not, R has to be added to your path variable you can add it by following these instructions:

1. Find the location of R's installation on your machine, usually its at `C:\Program Files\R\R-4.0.2\bin\x86`.
2. Open the start menu and type **View advanced system settings**.
3. Click on **Environment variables**.
4. Find **system variables**, **path** and click on **edit**. 
5. Click **new** and add the folder path for R, in this example its `C:\Program Files\R\R-4.0.2\bin\x86`.
6. Verify that R is callable by opening command prompt and running the `Rscript` command.

## Installing stable Crispinator
Download the Crispinator.zip file from the releases page. Extract the contents of this folder somewhere on your PC where you don't need admin rights for convenience. I usually leave it in C:\. There is a lot of files so extract it into a folder.

Find the `Crispinator.exe` file, this is the application and you can use it from here. However, to make accessing the application convenient, right click on `Crispinator.exe` and select create shortcut. Move this shortcut to the desktop and rename to `Crispinator.exe`. You can use this to access the application.

## Uninstall
For now, uninstalling is as simple as deleting the folder containing the Crispinator application as well as the shortcut on your desktop if you made one.

# For developers
## Installing R
Make sure at that the major version 4 of R is installed and Rscript is on your path as above. 

## Creating the development environment
This application was developed on python 3.8. All dependencies are in the requirements.txt file

clone the repo and install the python dependencies:
```
git clone -recursive https://github.com/vumc-mmi/CrispR.git
git checkout -b yourversion
cd Crispr
pip install -r requirements.txt # installs the python dependencies
```
Launch the application
```
py Crispinator.py
```
## Project structure
Some empty directories are required, namely a databases folder in the main folder structure and a folder called local_packages in src

```
Crispinator
     |
     |-databases
     |-gui
         |-Icons
         |-text
     |-src
         |-local_packages
         |-py
         |-R
         |-batch
         |-C#
     |-tests

```

The Crispinator.py is the main application and buttons are mapped here. The buttons are often, but not always in groups. The same functions used in the menubar are used in the toolbar as well. The button groupings in the menubar signals a function which is often grouped with a trigger. The trigger function is used in a switch statement to call the functions associated with that button. Below are some examples:

How the buttons would function:

```python

# function that define the buttons and their signals
def buttons(self):
    #lambda to pass args
    button1.triggered.connect(lambda: some_group_functions(trigger='trigger1')) 
    button1.triggered.connect(lambda: some_group_functions(trigger='trigger2'))

# Functions that do button processes
def func_runner1(self):
    print("do function 1")
def func_runner2(self):
    print("do function 2")

#switch statement that takes the signals from the buttons
def some_group_functions(self, trigger):
        switch = {
            'trigger1': self.func_runner1,
            'trigger2': self.func_runner2,
        }
        switch.get(trigger, None)()
```
Each button is mapped to a dialog which is in `src\py\dialogs.py`. User input is returned from the dialog using a out function as a dictionary. The functions as above trigger the new dialog (if necessary)

example:
```python

From src.py.dialog import *

# Instantiate the dialog
dialog = My_new_dialog(**kwargs)

# Execute
if dialog.exec_():
    # data from a out function form My_new_dialog in dialogs.py
    user_data = dialog.out()

```
Finally intensive processes are passed to a different thread using worker functions located in `src\py\workers.py` to keep the gui from locking.

example:
```python
from src.py.workers import *

# Instantiate the new worker
worker = My_New_Worker(**kwargs)

# add to the threading pool
self.threadingpool.start(worker)

# Do stuff while thread is running
while self.threadingPool.activeThreadCount() == 1:
    QtWidgets.QApplication.processEvents() # keeps gui active
    self.statusBar().showMessage("Doing difficult task ...")

# Do stuff after process is finished
if self.threadingPool.waitForDone():
    # rerender and recalculate things 

```
This is the general flow of the major functions in Crispinator. The data is then displayed using pandas dataframes to the table widget. Once finished add new unit tests in the `tests` folder applicable to the process you worked on. I use the native unit test framework.

