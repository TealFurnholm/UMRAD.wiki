# Get Inputs
This is a huge series of united databases with dozens of file inputs. 
 - Some of these can be downloaded easily - if VERY slowly. 
 - Others have to be manually downloaded
 
## Downloadable files
 - Ideally you can open various shells and download as parallel as your internet can handle
 - Some of these files are quite huge, may take days - patience!
 - If for some reason the download stops you can try (--continue) with your wget commands

I'm breaking these down by database, though they are going all into the same "INPUTS" folder.



## Taxonomy
```python
wget -O new_taxdump.tar.gz https://ftp.ncbi.nih.gov/pub/taxonomy/new_taxdump/new_taxdump.tar.gz
```

## Biological Compounds
```python
wget -N https://pathbank.org/downloads/pathbank_all_metabolites.csv.zip    
wget -N https://hmdb.ca/system/downloads/current/hmdb_metabolites.zip
wget -O PubChem_substance_text_chebi_summary.csv 'https://pubchem.ncbi.nlm.nih.gov/sdq/sdqagent.cgi?infmt=json&outfmt=csv&query={%22download%22:%22*%22,%22collection%22:%22substance%22,%22where%22:{%22ands%22:[{%22*%22:%22chebi%22}]},%22order%22:[%22relevancescore,desc%22],%22start%22:1,%22limit%22:10000000,%22downloadfilename%22:%22PubChem_substance_text_chebi%22}'
wget -O PubChem_substance_text_biocyc_summary.csv 'https://pubchem.ncbi.nlm.nih.gov/sdq/sdqagent.cgi?infmt=json&outfmt=csv&query={%22download%22:%22*%22,%22collection%22:%22substance%22,%22where%22:{%22ands%22:[{%22*%22:%22biocyc%22}]},%22order%22:[%22relevancescore,desc%22],%22start%22:1,%22limit%22:10000000,%22downloadfilename%22:%22PubChem_substance_text_biocyc%22}'
wget -O PubChem_substance_text_hmdb_summary.csv 'https://pubchem.ncbi.nlm.nih.gov/sdq/sdqagent.cgi?infmt=json&outfmt=csv&query={%22download%22:%22*%22,%22collection%22:%22substance%22,%22where%22:{%22ands%22:[{%22*%22:%22hmdb%22}]},%22order%22:[%22relevancescore,desc%22],%22start%22:1,%22limit%22:10000000,%22downloadfilename%22:%22PubChem_substance_text_hmdb%22}'
wget -O PubChem_substance_text_kegg_summary.csv 'https://pubchem.ncbi.nlm.nih.gov/sdq/sdqagent.cgi?infmt=json&outfmt=csv&query={%22download%22:%22*%22,%22collection%22:%22substance%22,%22where%22:{%22ands%22:[{%22*%22:%22kegg%22}]},%22order%22:[%22relevancescore,desc%22],%22start%22:1,%22limit%22:10000000,%22downloadfilename%22:%22PubChem_substance_text_kegg%22}'
wget -N https://ftp.ebi.ac.uk/pub/databases/chebi/ontology/chebi.owl
```


## Reactions Database
```python
```

## Protein Database
```python
```

## ncRNA Database
```python
```

## Functions Database
```python
```




