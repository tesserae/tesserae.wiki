Performing a Tesserae Search
----------------------------
There are two basic steps to executing a Tesserae search: 1) generating and scoring a comparison between texts, and 2) generating a readable file of results. These two functions are performed by separate scripts.

The comparison is performed by the script 'read_table.pl' located in the '/cgi-bin' folder. It receives as options the names of the appropriate data folders for target and source texts (not the relative filepath; just the name of the folder itself), and the search parameters. An example looks like this:

<code>
perl cgi-bin/read_table.pl --target vergil.aeneid --source lucan.bellum_civile 
</code>

A  list of available options can be printed by adding the --help option. These options are the same as those listed on the 'advanced search' panel of the Tesserae website.

The read_table.pl script creates a folder containing Storable binaries of the search records. By default, this folder is generate in the main /tesserae directory and is named 'tesresults.' In order to actually read the results, it is necessary to convert Storable files to a particular readable format with the script 'read_bin.pl' in the 'cgi-bin' folder. The name of the results folder is fed to read_bin.pl as an argument, and the file format of the results is fed in as an option. 

For example:

<code>
perl cgi-bin/read_bin.pl tesresults --export csv > myresults.csv
</code>

The 'greater than' symbol ( > ) is used to send the results, normally printed directly to the terminal, into a text file of your choice.







