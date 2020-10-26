# General
This function populates the database with all the guide RNA's present in the genome from a specific PAM with a specific mismatch tolerance. This includes guide RNA's on the positive and negative strand as well as all the off targets for each guide RNA. This process does take a while to complete given the large number of calculations present. 

# Prediction
## For users
The guide RNA database can be populated by navigating in the menubar --> Guide RNA, accessing the shortcut __Predict gRNA__ in the toolbar or by using __Control + H__ keys on your keyboard. This will pop up a dialog with the search parameters for populating the database with guide RNA's and their off targets. All guide RNA's for a specific PAM and the maximum mismatches stipulated will be searched and saved. 

|parameter|Description|
|---------|-----------|
|Cas9 origin|The organism from whence the cas9 was cloned|
|PAM| The PAM sequence associated with the cas9|
|mismatches| The maximum number of mismatches to tolerate|
|Cores| Number of cores to use, default is half of the cores in your system|
|Circular| Is the genome linear or ciruclar|
|Organism| The organism that you would like guide RNA's for, to create a organism see [databases page](https://github.com/JamesGallant/CrispR/wiki/Database)|
|Taxonomy ID| The taxonomy ID for your organism. Can be found on [NCBI](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi)|
|Lookup taxonomy ID | Crispinator will attempt to find the taxonomy ID based on your organism automatically, may differ from NCBI |

Searching the guide RNA's will take a while, if it seems like the program is frozen, its not. Its done searching once the progress bar at the bottom of the screen has returned to zero. The system is now ready to do new operations. 

## For developers
Finding guide RNA's in the database is where R comes into play and makes extensive use of the R wrappers `src/py/predict_grna.py` which calls `src/R/predict_gRNA.py`. The metadata from the dialog is passed to a R script via an configuration file saved in a temporary directory. This temporary directory is used by R and its dependencies to create the all of the files and we read them back with pandas, format and use pandas to move the data into the sqlite3 database. All of these functions run in a thread to keep the ui active. 

overview:
```
Crispinator.py --> Dialogs.py --> Crispinator.py --> workers.py --> predict_gRNA.py --> find_gRNA.R --> workers.py --> annotate_off_target.py --> Workers.py --> Crispinator.py
```
Signals:
- Menubar --> Guide RNA --> Search
- Toolbar --> predict gRNA
- Shortcut --> ctrl+H

trigger function:
`grna_functions(trigger='search')`

runner function:
`grna_search_runner()`

```python
from src.py.dialogs import SearchGrnaDialog
from src.py.workers import FindgRNA_worker
from src.py.database_tools import Database, CreateDatabaseMethod

# both database and cas9 lists are initiated in __init__
search_grna = SearchGrnaDialog(database_list=list_of_databases, cas9_list=list_of_cas9)

# Run dialog
if search_grna.exec_():
    # Data is collected as a dictionary from the .out() function
    user_data = search_grna.out()
    
    # assigning keys
    chosen_org = user_data['organism']
    is_circular = user_data['chromosome']
    mismatch = user_data['mismatch']
    pam = user_data['pam']
    tax_id = user_data['taxonomy_id']
    cores = user_data['cores']

    # make tempdirs for read/write operations
    if not "temp" in os.listdir(self.root):
        os.mkdir(os.path.join(self.root, "temp"))
        tempdir = os.path.join(self.root, "temp")

    #write the genome, gff and multigene fasta files to this directory, required by R

    # populate and write a configuration file to the tempdir. This config file is passed to worker funcitons
    config_file = {
                'organism': [f"{genus} {species} {strain}"], # Organism name all fields required
                'taxonomy_id': [tax_id], 
                'circular_chromosome': [is_circular], #Bool
                'input_file': [os.path.join(tempdir, f"{chosen_org_modified}_genes.fasta")], # path to multigene fasta in tempdir
                'gff_file': [os.path.join(tempdir, f"{chosen_org_modified}.gff")], # path to gff in tempdir
                'find_gRNA_with_cutsites': ["FALSE"], # True to force cutsites
                'find_paired_gRNA': ["FALSE"], # True to force paired
                'BSgenome': [bsgenome_package], # Name of installed BSgenome package
                'chromosomes_to_search': ["all"], # Can selectively search chroms
                'min_gap': [0], # defaults from CrisprSeek package
                'max_gap': [20], # defaults from CrisprSeek package 
                'gRNA_size': [20], # defaults from CrisprSeek package
                'max_mismatch_gRNA': [mismatch], 
                'PAM_sequence': [pam],
                'PAM_length': [len(pam)],
                'n.cores': [cores],
                'scoring_method': ["CFDscore"] # leave here so it doesnt break, we don't use it though
            }
    # write the config to temp
    # Run the worker
    findgRNA_worker = FindgRNA_worker()
       
    # Once the thread is completed
    #Connect to a database
    database = Database(database=chosen_org_modified)
    # run the function to create the tables
    database.create_gRNA_database(summary=os.path.join(global_gRNA, "Summary.xls"),
                                          offtarget=os.path.join(global_gRNA, "OfftargetAnalysis.txt"),
                                          config_file=os.path.join(tempdir, "config.txt"))     


```