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

