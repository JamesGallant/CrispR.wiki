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
This function is useful for getting a database from another person running Crispinator. A specific use case is where a database is ahead of your own and you do not want to spend the time searching new PAM sequences. Make sure to first __Remove organism__ before importing a database. 
