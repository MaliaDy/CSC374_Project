# Dataset: Large-scale, Stratified, Fully Annotated Acoustic Forest Soundscape Dataset of Avian Vocalizations from Eastern North America

## Overview
This dataset contains a collection of three related fully-labeled acoustic datasets with associated recordings, annotation text files, and metadata files.
The dataset provides strongly-labeled of acoustic recordings from 104 recording locations in northeastern US. It supports the development and evaluation of automated bioacoustic analysis methods across ecology and machine learning. Additionally, these high-quality annotated datasets can be used to address other ecological and behavioral questions, including evaluating geographic variation in bird song types and song production, the temporal relationships between intra- and interspecific vocalizing individuals, and the phenology of singing behavior across species.

## Data Organization
The collection is organized into three datasets: datasetACAD, dataseMABI, and dataseSIMR. Recording and annotation for each datasets are distributed as .zip archives to reduce storage size and improve transfer efficiency. Each dataset contains individual files corresponding to 10-minute recording file. Annotation files are named to match their associated recordings, ensuring direct pairing after extraction.

## Folder Structure
```
.
├── ReadMe.txt                                   # dataset description
│
├── data_dictionary.csv                        # field definitions for all metadata CSV files and annotation TEXT files
├── site_metadata.csv                          # metadata for each recording locations including WGS84 coordinates
├── recording_metadata.csv                # metadata for each 10-min recording
├── species_metadata.csv                    # AOU species code reference table
│
├── AudioTestFileForRecorders.wav     # microphone test signal
│
├── DatasetACAD_Recordings.zip        # 10-min FLAC recordings in DatasetACAD (n = 396)
├── DatasetACAD_Annotations.zip       # annotation text files corresponding to 10-min recordings in DatasetACAD (n = 396)
│
├── DatasetMABI_Recordings.zip         # 10-min FLAC recordings in DatasetMABI (n = 477)
├── DatasetMABI_Annotations.zip       # annotation text files corresponding to 10-min recordings in DatasetMABI (n = 477)
│
├── DatasetSIMR_Recordings.zip         # 10-min FLAC recordings in DatasetSIMR (n = 429)
├── DatasetSIMR_Annotations.zip       # annotation text files corresponding to 10-min recordings in DatasetSIMR (n = 429)
```

## File Types
.flac: lossless audio recordings (10-minute segments)
.text: structured annotation files
.csv: structured metadata files

## File Descriptions

### ReadMe.txt
A text file describing the overall folder structure and content of each item of the collection.

### data_dictionary.csv
A CSV file describing column names and descriptions of each column in the three metadata files and annotation selection files generated using Raven Pro 1.6.

### site_metadata.csv
A CSV file in which each row represents a recording site where an automated recording unit (ARU) was deployed. Includes site and park identifiers, geographic coordinates (WGS84 latitude and longitude), the number of 10-minute recordings collected at the site, and indicators of whether the site was recorded in 2022 and 2023.

### recording_metadata.csv
A CSV file representing metadata for each 10-minute recording in the collection. It includes information on the dataset identifier, unique file identifier, recording filenames, corresponding annotation text filename, year, date, and time of recording, and annotator identifier for the three rounds of annotation.

### species_metadata.csv
A CSV file with a list of scientific names, common names, and 4-letter AOU codes (American Ornithological Union codes), and number of annotations for the respective species in the three datasets of the bird species in the dataset. It also includes codes used for unknown and mammal vocalization.

### AudioTestFileForRecorders.wav
A WAV audio file designed for pre-deployment microphone testing, containing pure tones from 500 to 9,500 Hz at 1 kHz intervals and five amplitude levels per frequency.

### DatasetACAD_Annotations.zip, DatasetMABI_Annotations.zip, DatasetSIMR_Annotations.zip
Compressed archives containing annotation files corresponding to each 10-minute recording in the respective dataset. Annotation files were generated in Raven Pro 1.6 and include time- and frequency-bounded acoustic events. A description of each field in the selection annotation text file is described provided in data_dictionary.csv.

### DatasetACAD_Recordings.zip, DatasetMABI_Recordings.zip, DatasetSIMR_Recordings.zip
Compressed archives containing 10-minute audio recordings for each dataset in FLAC format. Each recording corresponds one-to-one with an annotation file sharing the same base filename.

## Data Volume Summary
- Total 10-minute recordings: **1,302**
- Total annotation text files: **1,302**
- Total recording locations: **104**
- Total species recorded: **88**

## Reproducibility
File naming conventions ensure deterministic pairing between recordings and annotations. Each annotation file corresponds exactly to one audio file with the same base filename.

## Data Usage
Despite a rigorous multi-stage annotation process, the final dataset may still contain a small number of unlabelled sounds from birds and mammals. These omissions are inherent to the manual review of large-scale recordings, where high-density choruses or faint, distant signals may elude detection. The frequency bounds of annotation boxes for the same species varied across annotators. Hence, we recommend standardizing padding across frequency bounds around vocalizations to use vocalization-level frequency information. Recordings were restricted to clear-weather conditions to ensure high-quality annotations. As a result, the dataset underrepresents acoustically challenging environments (e.g., wind or rain), and classifier performance metrics derived from these data may be optimistic relative to real-world deployment conditions.

## Recommended Citation
[To be added upon DOI assignment]

## License
Creative Commons Attribution 4.0 International (CC BY 4.0)

## Contact
For questions or additional data requests, please contact:  
**Pooja Panwar**  
Department of Biological Sciences, Dartmouth College, Hanover, New Hampshire, USA  
✉️ pooja.panwar.gr@dartmouth.edu