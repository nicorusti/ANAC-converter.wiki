# L. 190 xml downloader
The download.py scripts provides an easy way to batch download and keep up to date  all Italian public contracts xml from thousands of public administration's websites. 

# Instructions 
run 

    checkUpdates("http://dati.anticorruzione.it/data/L190.json")

where passed URL points to the json dataset of the ANAC open data Portal. Press CTRL+c one time to safely stop donwload. 

#### Tasks accomplished
The scripts automatically downloads and keeps updated "datasetANAC.json" from ANAC [open data portal](http://dati.anticorruzione.it/L190.html). This file contains links to all Italian administration's xml datasets. 
New datasets found in "datasetANAC.json" are added to "downloadInfo.json". For details about downloadInfo.json see [example.](https://github.com/nicorusti/ANAC-converter/blob/master/samples/downloadInfo.json)
 
Anac dataset may contain links to both index xml files or data xml files, which contain contracts data. Index files are parsed and datasets linked by index files are downloaded too. 

Already downloaded datasets are updated by checking http header "Content-Length" or "Last-Modified" fields. 

#### Download control information
It is stored in downloadInfo.json as in example: 

    "data": [
        {
            "CodiceFiscale": "01302970932",
            "DataAggiornamento": "23/04/2015 11:16:19",
            "DataUltimoTentativoAccessoUrl": "31/03/2015 13:49:39",
            "EsitoUltimoTentativoAccessoUrl": "SUCCESSO",
            "IdentificativoPEC": "002591C8-7324-4811-97E3-ED4066EAA3FE@telecompost.it",
            "RagioneSociale": "AZIENDA OSPEDALIERA SANTA MARIA DEGLI ANGELI",
            "URL": "http://www.aopn.sanita.fvg.it/stc/avcp-xml/indice_O06002_avcp_dataset_2014.xml",
            "files": [
                {
                    "URL": "http://www.aopn.sanita.fvg.it/stc/avcp-xml/indice_O06002_avcp_dataset_2014.xml",
                    "convertedToJson": false,
                    "downloaded": true,
                    "fileName": "0c85a2e5dafae8baefa326ff365b28f488c80869_index.xml",
                    "lastDownloadTry": 1431203954.0,
                    "lastHeaderCheck": 1431203954.0,
                    "lastUpdateServer": 1422609416.0,
                    "parseable": true,
                    "sizeLocal": 1456,
                    "sizeServer": 1456,
                    "type": "index"
                },
                {
                    "URL": "http://www.aopn.sanita.fvg.it/stc/avcp-xml/O06002_avcp_dataset_2012.xml",
                    "convertedToJson": false,
                    "downloaded": true,
                    "fileName": "8ecb76fefcb0574a2f41b886e4b7635310c93fdc.xml",
                    "lastDownloadTry": 1431203955.0,
                    "lastHeaderCheck": 1431203956.0,
                    "lastUpdateServer": 1404220315.0,
                    "parseable": true,
                    "sizeLocal": 377451,
                    "sizeServer": 377451,
                    "type": "data"
                }
For more details see [full example.](https://github.com/nicorusti/ANAC-converter/blob/master/samples/downloadInfo.json). File is written at the end of script execution. in case of uncatched exception, file "errorDownloadInfo.json" is written. 
 
+ "lastDownloadTry" , "lastHeaderCheck", "lastUpdateServer" indicate a time in s since OS beginning date (usually 1 jan 1970 ). May depend on OS! 
+ "downloaded" is true if something is donwloaded, otherwise contains a string with error description
+ "fileName" is local filename, which is a sha1 hash of file url. Suffix "_index" is added for index datasets
+ "type" is "data" if xml is parseable and contains field "lotto", "inxed" if xml contains field "indice", unknown otherwise
+ "parseable": is true if downloaded file is a valid L.190 xml
+ "convertedToJson":is false after a xml is updated

#### Download folders and database
All data is donwloaded in a DOWN_DIR subfdirectory of the directory where script is run. 
"download" contains following elements: 
+ downloadInfo.json : information about file download
+ proposingStructures.json : a list of all administrations codice Fiscale, useful for data linking 
+ datasetANAC.json : a copy of json dataset downloaded from ANAC website 
+ xml files are downlaoded in  DOWN_DIR/codiceFiscale/XML_SUBDIR
+ non parseable xml files are downloaded in DOWN_DIR/codiceFiscale/JUNK_SUBDIR

# Settings 
#### Folders 
Edit download.py to change download folders. In case download folders are manually moved/removed, please change the filepath setting too: 


    DOWN_DIR="download/"
    ANAC_FILE=DOWN_DIR+"datasetANAC.json"
    INFO_FILE=DOWN_DIR+"downloadInfo.json"
    PROPOSING_STRUCTURES_FILE=DOWN_DIR+"proposingStructures.json"
    TEMP_DIR=DOWN_DIR+"temp/"
    XML_SUBDIR="xml/"
    JUNK_SUBDIR="junk/"

#### Http parameters
Set http user agent and timeout for connections (in s) by changing following parameters
    
    TIMEOUT=10 
    USER_AGENT='Mozilla/5.0'

Caution! Some servers may refuse connections from certain user agents!

#### Minimum update intervals 
Set header check and download again interval by changing, in seconds: 

    HEADER_CHECK_INTERVAL=86400*3
    DOWNLOAD_INTERVAL=86400  #time since previous download in order to download again dataset, if updated 

CAUTION! 
At first execution the script downloads (as far as now) about 190000 xml files from 18000 Italian public administrations websites. Data downloaded are more or less 4GB. Overall download takes approximatedly 24 hours. 

#### Download pause 
Program can be safely stopped and restarted by pressing *one time* CTRL+c. 
After pressing ONE TIME CTRL+c following message will appear: 
    
    KEYBOARD INTERRUPT
    Processed XXXX url in ANAC dataset XX% 
    Writing final downloadInfo.json
    DO NOT TERMINATE NOW to avoid database corruption!
    please wait...
    Downloaded or updated xx xml datasets

At next runtime, program will download not downloaded and to be updated datasets only. Remark: datasets are checked for updates only after HEADER_CHECK_INTERVAL seconds from previous check and are downloaded again only aftera  DOWNLOAD_INTERVAL since previous donwload .