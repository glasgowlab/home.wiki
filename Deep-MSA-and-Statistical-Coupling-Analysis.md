## 1. Compile a database of homologous sequences
* All of the scripts I used are available in _/ifs/scratch/home/mm6732/_. They will need to be modified with your correct file paths before running.
### A. Run phmmer
* Download [phmmer](http://hmmer.org/download.html  ) 
* The database used to compare sequences to is stored in the server at _/ifs/data/glab/uniref90_
* The command _phmmer -o output.txt query_protein.fasta /path/to/database_ will take in an input amino acid sequence fasta file and return a hmmer txt file with ranked homologs
### B. Filter homologs by EC number. This makes sure all of your homologs catalyze the same reaction.
* The phmmer output only contains the accession numbers, not EC numbers or sequences, so you will need to map the accession number to EC numbers. 
* Start by making a copy of the phmmer output with an additional column for ec numbers by mapping accession numbers to the uniref database. [accession_to_ec.py]
* Then filter the original phmmer output text file to only include the ec number you specify. [filter_phmmer_ec.py]
### C. Convert phmmer text file to fasta file with sequences 
* phmmer_to_fasta.py
### D. Filter for unique sequences 
* checkuniquespecies.py
## 2. Make an MSA
* Install [mafft](https://mafft.cbrc.jp/alignment/software/source.html) 
* Command line instructions for running are available on their website with different options for [algorithms](https://mafft.cbrc.jp/alignment/software/algorithms/algorithms.html)
## 3. Statistical Coupling Analysis
* Follow all the steps for installation, processing, and doing calculations available on the pySCA website https://ranganathanlab.gitlab.io/pySCA/install/







