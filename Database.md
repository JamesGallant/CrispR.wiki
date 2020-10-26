# Description

The database contains all the guide RNA's and other metadata associated with Crispinator. While the database forms the cornerstone of Crispinator there are a few functions that are very specific to the database. These include view metadata, add organism, remove organism, import database, export database and SQL. 

# Add organism
This handles adding the metadata for processing different organisms into the database

## For users
Clicking on the add organism icon in the toolbar or in the menubar it can be found under databases -> create database opens up a dialog which is used to create a new database. There are text fields and upload button's that require input to create the database. 

|field|Description|
|-----|-----------|
|Author| Your name|
|Department| Where you  work|
|Organism name| The name of the organisms requires three fields, __Genus__, __Species__ and __Strain__. Example: Mycobacterium tuberculosis H37Rv|
|Common name|What ever you like but should be one word. Example: Mtb|
|Genome fasta| Upload a fasta file of the full genome sequence|
|Gene fasta | Upload a fasta file that contains all the genes within the organism per fasta header|
|Gff file | Upload a GFF format annotation file|

The fasta and gff files can be downloaded from either mycobrowser or NCBI, although at the time of writing I only validated for Mycobrowser but both should work. These websites can be within Crispinator under the External tab of the menubar. In [Mycobrowser](https://mycobrowser.epfl.ch/) go to the [releases](https://mycobrowser.epfl.ch/releases) page and the three files can be found under _genome sequences_, _individual gene sequences_ and _gff files_ respectively.

Once you press okay a R prompt will open which will show the processes that are currently running, once this is closed and the progress bar is finished the database is successfully created. 

## For developers

The overall flow for this section:
```
Crispinator.py --> dialogs.py --> Crispinator.py --> Worker.py --> build_reference.py --> BSgenome_builder.R 
```

The main purpose of this function is to create a SQLite3 database for the given organism as well as a BSgenome package that will be saved in the user's R libraries folder on their os, the path is typically at this location: `C:\Users\{user-name}\Documents\R\win-library\4.0`. 

Creating the database triggers from `database_functions(trigger="create_db")` which triggers `create_database_runner()`

I use this because it comes with python and creates files locally, so no worries with external servers. The down side is that the database has to be ported by users between sessions if they would like to share it. The SQLite3 database is stylized after the users input regarding the organisms with underscores as the separator. Example `Mycobacterium_tuberculosis_H37Rv.db`. The three uploaded files are added as tables in the database with the table names as `genes`, `genome` and `gff_file`.

These files are passed to `CreateDatabaseMethod(filepaths, metadata_dict)` which is an imported class from database_tools. The arguments are a dictionary containing the file paths obtained from each upload and the metadata_dict contains a dictionary with the text field information provided by the user. The filepaths creates the SQLite3 database and the metadata is used to create a dcf file for the creation of a BSgenome R package specific to the user's organism. The dcf file is saved in a temporary directory for processing in the Crispinator.py main application. The `BSgenome_worker` class is imported from `workers.py` to create the BSgenome package in a different thread as this is time consuming and uses the R shell. The `BSgenome_worker` class in turn imports the `BSgenome` class which is called from `build_reference.py`. The function `bsgenome_from_seed(seedfile)` takes the dcf file in temporary as a argument and calls the `BSgenome_builder.R` from R script using the `subprocesses` module. All scripts in R are called in this fashion from the R directory. The R shell will build the BSgenome package, tar it and save it in the local_packages directory. This package is subsequently installed in the users global R library directory so it will be available to R. 

# Remove organism
## For users
Removing a organism will delete the database and all it's contents from the application. This is permanent and cannot be undone, however if you do this by accident the database and the BSgenome file might be located in the recycle bin and can be restored from there. To remove a organism click on the **remove organism** icon or **Databases** --> **Remove Database** or **Control s** on the keyboard. This will open a dialog and display the databases and R packages created by the **add organism** method. It is important to choose the correct R package corresponding to the database. Crispinator will try and guess this but be sure to check it. Different databases and packages can be chosen by selecting the items in the drop down menu.

## For developers
The overall flow for this section:
```
Crispinator.py --> dialogs.py --> Crispinator.py
```
The dialog class used is `DeleteDatabaseDialog` and takes a list as input which is obtained on initiation, these lists are `self.availible_databases` and `self.availible_bsgenome`. The users choices are sent back with the `.out` method which returns a dictionary with the keys `database` and `bsgenome` which holds their names as values. These files are deleted and the lists are remade. The package is not deleted from `C:\Users\{user-name}\Documents\R\win-library\4.0` but it does not matter because re installation of the package will be detected automatically by R. This can be implemeted for brevity though.


Overview: 
```python
from src.py.dialogs import DeleteDatabaseDialog

delete_db_dialog = DeleteDatabaseDialog(database_list=self.availible_databases,
                                        bsgenome_list=self.availible_bsgenome)

# execute
if delete_db_dialog.exec_():
    dicts = delete_db_dialog.out()
    
    # clear for whole application
    self.availible_databases.clear()
    self.availible_bsgenome.clear()

    # do things and delete files

    # remake for whole application
    self.availible_databases = [str(os.path.splitext(items)[0]).replace("_", " ") for items in
                                        os.listdir(os.path.join(self.root, "databases")) if items != "test.db"]
    self.availible_bsgenome = [str(os.path.splitext(items)[0]) for items in
                                       os.listdir(os.path.join(self.root, "src", "local_packages"))]

```
# Import Database
## For users
This function is useful for getting a database from another person running Crispinator. A specific use case is where a database is ahead of your own and you do not want to spend the time searching new PAM sequences. Make sure to first __Remove organism__ before importing a database. Importing a database requires two files, namely the database ending with a __.db__ extension and a associated BSgenome file ending with __.tar.gz__. Upload these to make this database available for query within Crispinator. 

## For developers
The sqlite3 database is copied from the user file path which is obtained from the dialog. The filepaths of both the database and the BSgenome R package is held within a dictionary with the keys __database__ and __bsgenome__. The paths are the absolute paths and will be copied in the __databases__ directory or in __src/local_packages__ for the BSgenome file. The last function to run before completion is a command line wrapper for the R function __install_new_R_package(package_name=BSgenome file basename)__.

Overview
```
Crispinator.py --> dialogs.py --> Crispinator.py --> workers.py --> install_r_dependencies.py --> Install_custom_bsgenome.R --> Crispinator.py
```

Signals:
- Menubar: Databases -->  Import
- Toolbar: Import databases
- Shortcut: Ctrl+T

Trigger:
- import_database_function()

Crispinator.py
```python
import os
from src.py.workers import *
from src.py.dialogs import *

importer = ImportDatabase()

if importer.exec_():
    file_paths = importer.out() # capture from dialogs.py using .out() to return dictionary with filepaths

    #pass to workers to install package
    worker = Install_New_R_Package(package_name=os.path.basename(files['bsgenome'])) # assigns the worker
```

workers.py
```python
from src.py.install_R_dependencies import Installer
class Install_New_R_Package(QtCore.QRunnable, package_name): #package_name is the basename of the bsgenome package with .tar.gz 
    def __init__(self):
        #some init funcs
        self.installer = Installer(script="install_custom_bsgenome.R") # R script thats called

    def run(self):
        # call the wrapper script install_r_dependencies that will open the command line
        self.installer.install_external_bsgenome(bsgenome_path=os.path.join(self.root,
                                                                            "src", "local_packages",
                                                                            self.package_name))
```
# Export database
## For users
This function exports both a database and a BSgenome R package to a folder of your choice. This function is used to transfer a database to another instance of Crispinator that is running an out of date database or that does not have a specific organism installed. Database can be exported either by clicking on databases --> export in the menubar, on the icon with the name export database or by using the shortcut by pressing the control and y key. A dialog asking which database and corresponding BSgenome package should be exported. Crispinator attempts to guess the correct BSgenome package but verify that its the correct one before exporting. Select the file location and save. 

## For developers
This function copies the sqlite3 database and corresponding BSgenome package from the databases and src/local_packages folder respectively to the file location obtained from a `QFileDialog.getExistingDirectory` object. The specific files to be copied are obtained as two strings returned from the `.files()` function from the `ExportDatabase` class. 

overview
```
Crispinator.py --> dialogs.py --> Crispinator.py
```
Signals:
- Menubar --> Database --> export
- Toolbar --> Export database 
- shortcut --> Ctrl+y

trigger:
- exportfiles(trigger="database")

Crispinator.py
```python
from src.py.dialogs import ExportDatabase
import shutil

exporter = ExportDatabase(self)

#trigger the dialog
if exporter.exec_():  
    # Prompt user for file destination
    destination = str(QtWidgets.QFileDialog.getExistingDirectory(self, "Select Directory")) 
    # .files() returns the basename of database and bsgenome as strings, unpack like so
    database, bsgenome = exporter.files() 
    #copy with shutil
    shutil.copy(os.path.join(self.root, "databases", f"{database}.db"), destination)
    shutil.copy(os.path.join(self.root, "src", "local_packages", f"{bsgenome}"), destination)

```

# SQL interface
## For users
This is a SQL interface to quickly browse the database. To use this feature you need some basic knowledge of the structured query language. It is a very simple interface that is accessed through SQL commands only. I have added some dynamic functionality to do the most basic queries. The __database__ dropdown displays which database is currently connected, directly below the database dropdown is another dropdown that displays the tables in the database. The __genome__ table is the genome wide fasta file, the __genes__ table is a multifasta of all the genes in the genome, the __gff_file__ table is the annotation file, the __global_grna__ table contains all of the guide RNA's present in the database and the __global_offtarget__ table contains all of the offtargets related to the guide RNA's present in __global_grna__. By switching selections of these tables a SQL statement appears that can be used to extract all the data from the chosen table. To learn more about SQL, follow the [w3 tutorial](https://www.w3schools.com/sql/).

The SQL interface can be accessed in the following ways:
- Menubar --> Database --> SQL
- Toolbar --> SQL
- Control + D

## For developers
Any SQL query you can fit on one line is valid. The queries run in different threads to stop the UI from locking. The data will be displayed in the main window. The SQL queries are not sanitized and queries like `DROP TABLE _table name_` is valid at this point. The data is displayed in a `QTableView()` object that takes a custom model that displays data from a pandas dataframe. As such, the database is accessed with pandas SQL interface. 

overview 
```
Crispinator.py --> dialogs.py --> workers.py --> database_tools.py --> dialogs.py
```
Signals:
- Menubar --> Database --> SQL
- Toolbar --> SQL
- Ctrl+D

Triggers:
- database_functions(trigger="sql")

Crispinator.py
```python
from src.py.dialogs import * 

# signals..

def database_functions(trigger):
    # other triggers...
    if trigger == "sql":
        sql_dialog_function()

def sql_dialog_function():
    #SQLDialog from dialogs.py
    sql_dialog = SQLDialog(database_list=list_of_databases_in_databases_folder)
    
    #trigger the dialog
    sql_dialog.exec_()

```
dialogs.py
```python
import pandas as pd

from PyQt5 import QtWidgets, QtGui, QtCore
from src.py.pandashandler import PandasModel
from src.py.workers import CustomSQL_worker

class SQLDialog(QtWidgets.QDialog):
    def __init__(self, list_of_databases_in_databases_folder):
        # init methods
    # Functions to make everything work
    #running in a worker just in case query takes long to complete
    def run_sql(self):
        #assign worker, str:database_file is the user selected file, str:statement is the SQL query
        worker = CustomSQL_worker(database=database_file, sql_query=statement) # calls a SQL query through pandas and writes to tempfile
        self.threadingPool.start(worker)
        
        # read the tempfile
        self.dataframe = pd.read_csv(filepath_or_buffer=os.path.join(self.root, "temp", "query.txt"), sep=",")
        # create the custom model
        model = PandasModel(self.dataframe)
        # Display the model
        self.tableView.setModel(model)
```