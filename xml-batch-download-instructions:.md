# DOWNLOAD OF XML FILES 
The download.py scripts provides an easy way to batch download and keep up to date  all Italian public contracts xml from thousands of public administration's websites. 

#Download folder setting
All data is donwloaded in a "download" subfdirectory of the directory where script is run. 
"download" contains following elements: 
+ downloadInfo.json
+ datasetANAC.json
+ a folder named with Codice Fiscale for each public administration. 
Open download.py to change download folders. In case download folders are manually moved/removed, please change the filepath also as follows 


    DOWN_DIR="download/"
    ANAC_FILE=DOWN_DIR+"datasetANAC.json"
    INFO_FILE=DOWN_DIR+"downloadInfo.json"
    PROPOSING_STRUCTURES_FILE=DOWN_DIR+"proposingStructures.json"
    TEMP_DIR=DOWN_DIR+"temp/"
    XML_SUBDIR="xml/"
    JUNK_SUBDIR="junk/"

# Http client settings 
Set user agent and timeout for connections (in s) by changing following parameters
    
    TIMEOUT=10 
    USER_AGENT='Mozilla/5.0'
Caution! Some servers may refuse connections from certain user agents!

# CAUTION! 
At first execution the script downloads (as far as now) about 190000 xml files from 18000 Italian public administrations websites. Data downloaded are more or less 4GB. Overall download takes approximatedly 24 hours. 

Program can be safely stopped and restarted by pressing *one time* CTRL+c. 
After pressing ONE TIME CTRL+c following message will appear: 
    
    KEYBOARD INTERRUPT
    Processed XXXX url in ANAC dataset XX% 
    Writing final downloadInfo.json
    DO NOT TERMINATE NOW to avoid database corruption!
    please wait...
    Downloaded or updated xx xml datasets

At next runtime, program will download new datasets only. 
