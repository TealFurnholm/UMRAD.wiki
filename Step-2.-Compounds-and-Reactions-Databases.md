## Compounds and Reactions
Now to create the 
1. Biological compounds and 
2. Enzyme and transport reactions databases.<p>

These are 2 separate databases but must be made together. Because of the errors that persist in public repositories, I have separated the curation of each repository and track/indicate which each data set came from. There are a few modifications I've created.
 - All reactions were arranged to be either bi-directional (reaction goes in "both" directions) or left-to-right (LTR)
 - Where possible, the location of the compound 

## PROCESS
## 1. Get Function ID <-> Name Conversions 
Will be needed for later annotations and for various 'omics secondary analyses
 * Download script [here](https://github.com/TealFurnholm/UMRAD/blob/main/Get_Function_Names.pl):
>     perl Get_Function_Names.pl

## 2. Download BioCyc - requires manual input!
 * Request license: https://bioinformatics.ai.sri.com/ptools/licensing/ptools-license-intermediate.shtml
   * From the distribution email: paste the **URL** of your biocyc distribution into the wget command below: 
   * ex: wget -O biocyc_web.txt --no-check-certificate https://bioinformatics.ai.sri.com/ecocyc/dist/flatfiles-123456789
 * Download script found [here](https://github.com/TealFurnholm/UMRAD/blob/main/Get_BioCyc.pl)
   * The username and password comes in your distribution email, is NOT your biocyc login!!
   * run commands in shell:
```
wget -O biocyc_web.txt --no-check-certificate https://bioinformatics.ai.sri.com/ecocyc/dist/flatfiles-123456789/
grep -oP "http.*\.tar\.gz" biocyc_web.txt > biocyc_files.txt
perl Get_BioCyc.pl -pwd=password -usr=username -in=biocyc_files.txt
```

## 3. Get some additional cross-references 
 - Get BioCyc monomer to rxn conversions
[here](https://github.com/TealFurnholm/UMRAD/blob/main/Convert_BioCyc_Monomers.pl)
 - Get Kegg genes to reactions
[here](https://github.com/TealFurnholm/UMRAD/blob/main/Convert_Kegg_Genes.pl)
```
perl Convert_BioCyc_Monomers.pl
perl Convert_Kegg_Genes.pl
```

## 4. Create the databases
* Download these scripts
   - [BioCyc](https://github.com/TealFurnholm/UMRAD/blob/main/Create_CPD-RXN-DB_BIOCYC.pl)
   - [Kegg](https://github.com/TealFurnholm/UMRAD/blob/main/Create_CPD-RXN-DB_KEGG.pl)
   - [Rhea](https://github.com/TealFurnholm/UMRAD/blob/main/Create_CPD-RXN-DB_RHEA.pl)
   - [Other](https://github.com/TealFurnholm/UMRAD/blob/main/Create_CPD-RXN-DB_OTHERDB.pl)
 * run commands in one or multiple shells
```
perl Create_CPD-RXN-DB_BIOCYC.pl
perl Create_CPD-RXN-DB_KEGG.pl
perl Create_CPD-RXN-DB_RHEA.pl
perl Create_CPD-RXN-DB_OTHERDB.pl
```

### Compounds
 * Cross maps ids from Chebi, Kegg, Biocyc, Inchi, PubChem, and HMDB
 * Gets molecular mass, formula, and charge
>  - BIOCYC_CPD_DB.txt  
>  - CHEBI_CPD_DB.txt  
>  - HMDB_CPD_DB.txt  
>  - KEGG_CPD_DB.txt      
>  - PUBCHEM_CPD_DB.txt
>  - PATHBANK_CPD_DB.txt

* Combine the CPD_DB files with this script:
```
perl Merge_CPD_DB.pl
```

### Reactions
 * Cross maps ids from Rhea, Kegg, and Biocyc
 * Gets rxn direction, reactants and products
 * Gets kegg gene/biocyc monomer/EC #/uniprot id to reaction conversions
>  - BIOCYC_RXN_DB.txt  
>  - KEGG_RXN_DB.txt    
>  - RHEA_RXN_DB.txt
Just concatenate the RXN_DB files
```
cat *RXN_DB.txt > MERGED_RXN_DB.txt
````
 

## New Feature! The scripts generate the compound location (inside cell, outside cell) before and after reaction to determine whether the protein/transporter is an (import, export, biport, noport). This way you can track the flow and transformation of biological molecules between organisms. 








