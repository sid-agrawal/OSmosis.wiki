This page details how one might import CSV data of OSmosis model state into Neo4j. You must have an extracted OSmosis model CSV sheet ready, or you may use the sample one provided [here](https://github.com/user-attachments/files/16274205/extraction.csv).

## 1. Get the Neo4j instance connection details
If you do not already have access to a Neo4j instance, you can create a either a local or cloud instance by following instructions [here](https://neo4j.com/docs/operations-manual/current/installation/). 
    
The instance URL and password can then be found at https://console.neo4j.io/

## 2. Prepare a publicly accessible CSV file for Neo4j to access
You can do this any method you'd like, but the instructions here will be for Google Sheets. Refer to the [Cypher documentation](https://neo4j.com/docs/getting-started/data-import/csv-import/) for more details.

1. Create a new Google Sheets with the OSmosis model data and enable a shareable link. You can leave the link as `restricted` if desired.
2. In Google Sheets, click `File > Publish to the web`. Choose the correct sheet and set the link type to `CSV`. Take note of the URL shown here.

## 3. Update the config file with your connection details
Under the [OSmsosis/scripts](https://github.com/sid-agrawal/OSmosis/tree/cellulos/scripts) directory, edit the [config.txt](https://github.com/sid-agrawal/OSmosis/blob/cellulos/scripts/config.txt) file by replacing placeholders with your Neo4j instance's values.

## 4. Update the import script with your publicly-accessible CSV URL
Under the [OSmsosis/scripts](https://github.com/sid-agrawal/OSmosis/tree/cellulos/scripts) directory, edit the [import_csv.py](https://github.com/sid-agrawal/OSmosis/blob/cellulos/scripts/import_csv.py) file to include the CSV URL set up in step 2. 

## 5. Run the script to import data
Run `python import_csv.py <idx>`, where `<idx>` should be replaced with the index of the CSV URL to import defined in [import_csv.py](https://github.com/sid-agrawal/OSmosis/blob/cellulos/scripts/import_csv.py). The script automatically deletes any previously imported data. 

You can now open the Neo4j instance and perform queries.

## Sample queries

### Show all nodes
```
MATCH path=(a)-[r*]->(b)
RETURN path
```

### Find all edges between a PD and a resource by ID, show all possible intermediate nodes
```
MATCH path=(a)-[r*]->(b)
WHERE a.ID = 'PD_1' AND b.ID = 'MO_4_1'
RETURN path
```

### Find edges between a PD and resource by ID, limiting hops shown
```
MATCH path=(a)-[r]->{1,3}(b)
WHERE b.DATA='VMR'
RETURN path
```

### Find common resources between two PDs
```
MATCH (pd1:PD)-[:HOLD*]->(sharedResources:RESOURCE)<-[:HOLD*]-(pd2:PD)
WHERE pd1.ID = 'PD_1' AND pd2.ID = 'PD_2'
RETURN sharedResources
```

