# Requirements:
`Python 3.x`

User is free to install the dependencies in base environment or setup a new virtual environment.

# Installation:

Use the `requirements.txt` provided in the package to install all the dependencies.

```
pip3 install -r requirements.txt
```


# Usage:

``` bash
sra-metadata-explorer -q <QUERY> [-o <OUTPUT>] [-m <quick or full>] [-f] [-h]
```
* `-q` is mandatory
* arguments shown in `[]` are optional

# Arguments

|short|  long       |default|description |
|-----|--------     |-------|------------|
|-q   |  --query    |       |Query string to search the SRA. Please use quotes '' if the query contains multiple words. eg: `PRJNA868738` <br /> `SRR15736787` <br /> `'PRJNA761299 OR SRR15736787'` <br /> `'trna[Text Word] AND "Danio rerio"[Organism]'` <br /> `'(2008[Publication Date] : 2009[Publication Date]) AND "arabidopsis thaliana"[Organism]'` <br /> `'petals[Text Word] AND Arabidopsis thaliana[Organism]'` <br /> Please refer <https://www.ncbi.nlm.nih.gov/sra/docs/srasearch/> to learn more about basic and advanced search in NCBI SRA. <br /> (required) |
|-o   | --output    |pwd    |Output directory to store the results. <br /> (default: `pwd`) |
|-m   |  --mode     |quick  |`quick` mode dumps the run level metadata, whereas `full` mode attempts to retrieve both the run level and sample level metadata. <br /> `full` converts the metadata from JSON to CSV for each run accession. `full` mode might not work with all complex queries. <br /> (default: `quick`) |
|-f   |  --fastq    |       |Locate the web address to the raw data and generate a script to download the fastq file(s). Depending on the number of fastq files to be searched, this can take some time. <br /> (disabled by default) |
|-h   |  --help     |       |Show this help message and exit. |


# Output

* The tool organizes the output in 3 folders: 
  * `sra_browser/fastq_source` contains the bash script to download the raw fastq files. These files are generated when `-f` argument is enabled.
  * `sra_browser/metadata_json` contains the run-level metadata of each SRA run accession in `.json` format. These files are generated when either `-m quick` or `-m full` is enabled.
  * `sra_browser/metadata_text` contains the run-level and sample-level metadata of each SRA run accession in `.csv` format. This takes longer than the `-m quick` mode. These files are generated when `-m full` is enabled.


# Troubleshooting

-   Check your internet connection.

-   Find the `failed_to_parse.txt` file in the output directory. It contains a list of run accessions that most likely have incorrect or missing metadata in SRA.


# Troubleshooting

-   Check your internet connection.

-   Find the `failed_to_parse.txt` file in the output directory. It contains a list of run accessions that most likely have incorrect or missing metadata in SRA.