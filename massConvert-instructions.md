#### Instructions: 
script must be in same directory with download.py. Run, in order 

    convertAll()
    stats()

#### Tasks accomplished
The script calls xmlToJson.py to convert all correctly downloaded/updated files into json. 
Furthermore, metrics for each dataset can be aggregated. 

#### Folders
Script uses same folders of download.py . Valid xml files are converted to json and saved in DOWN_DIR/codiceFiscale/JSON_SUBDIR. 
In each folder DOWN_DIR/codiceFiscale creates file stats.json which aggregates statistics for all xml files of an administration. 

#### Settings: 

    JSON_SUBDIR="json/"
    STATS_FILE="stats.json"