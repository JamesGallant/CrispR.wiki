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
|Organism| The organism that you would like guide RNA's for, to create a organism see