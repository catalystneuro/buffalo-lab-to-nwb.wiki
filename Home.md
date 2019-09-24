## Project outline
![](https://drive.google.com/uc?export=download&id=13SvzJcgM2OMSBsa2-R0kxblqc1C5cM1u)

## Detailed Project Plan

### Phase 1:
- [x] Create `NWBFile`
  - [x] Get metadata from Yoni and set in `NWBFile`
    - [x] Need experiment description, session description, session ID, identifier, session start time, what to use as timestamps reference time, protocol, keywords, notes, stimulus notes
  - [x] Create electrodes and electrode groups and add to `NWBFile`
    - [x] Which electrodes belong in which electrode group?
  - Note: we have a file for Yoni to input
- [x] Process sorted spikes
  - [x] Parse .nex5 data file
  - [x] Add to `Units` table with appropriate columns
- [x] Process LFP and spike-thresholded data
  - [x] Parse .mat data file
  - [x] Create and add `ElectricalSeries` and `LFP` data types and add to `NWBFile`
- [ ] Process Neuralynx events
  - [x] Parse Events.nev data file -- Yoni has already processed this
  - [ ] ~~Encode events in NWBFile~~ **Confirm that events match events from other data sources**
- [x] Process behavioral and eye data
  - Yoni wrote scripts to process behavioral and eye data
  - [x] Parse Eye*.ncs data files
  - [x] Parse .mat data file
  - [x] Parse SP_Ymaze_Log_*.txt files
  - [x] Parse SP_Ymaze_EyeLog_*.txt files
  - [x] Parse SP_Ymaze New_Log_*.txt files
  - [x] Parse SP_Ymaze New_EyeLog_*.txt files
  - [x] Parse SP_Calibration_Log_*.txt files
  - [x] Parse SP_Calibration_EyeLog_*.txt files
  - [x] Parse SP_Calibration_CalibrationLog_*.txt files
  - [ ] Why do some files have a "replay" suffix? **Emailed Yoni 2019-08-27 about**
  - [x] Create `TimeSeries` and other data types and add to `NWBFile`
- [ ] Address remaining files:
  - [x] What does DataProcessingErrors.nde contain?
    - Ignore because it should be empty (16 kb header only)
  - [ ] What do GR001.ncs to GR004.ncs represent? Ground recordings? That would make sense given the 124 data channels and the likeliness that they have a 128 channel system. 
    - These are ground recordings and the four should be the same. We should store one just in case.
    - [ ] Store a ground recording. Verify that the four are the same. 
  - [x] How do the SE*.nse (single electrode spike record) and SEGR*.nse files relate to the other files?
- [x] How to handle VR data?
  - We discussed this with Yoni
- [x] Make presentation on phase 1
  - [x] Demonstrate usage of NWB community analysis and visualization tools on this data


### Phase 2:
- [ ] Push new data through conversion pipeline
  - Waiting on Yoni to send processed behavior
- [ ] Integrate Yoni's filtering, downsampling, and spike thresholding python script
- [ ] Follow up with Jon about electrode position
- [ ] Create NLX RecordingExtractor in [SpikeInterface/spikeextractors](https://github.com/SpikeInterface/spikeextractors)
- [ ] Copy over relevant metadata and data parsing from Phase 1
- [ ] Process spike-thresholded data
  - [x] Parse .mat data file
  - [ ] Create `ElectricalSeries` / `SpikeEventSeries` types and add to `NWBFile`
  - [ ] Verify that timing of sorted spikes matches spike-threshold events
- [ ] Make spike-thresholded data in NWB work with Plexon Offline Sorter
  - [ ] Write converter for NWB to binary or .mat for input into Plexon Offline Sorter (https://plexon.com/wp-content/uploads/2019/02/Offline-Sorter-v4-User-Guide.pdf) page 247 OR 
    - Write separate script that takes NWB file, name of an ElectricalSeries in acquisition, and channel number as input, and outputs a binary file that can be imported into Plexon Offline Sorter with certain importing parameters. 
  - [ ] ~~Write ephys-only C++ API for reading and writing NWB files and ask Plexon to use it to implement an NWB importer/exporter~~
- [ ] Make presentation on phase 2 (meeting late October)
  - [ ] Demonstrate usage of NWB community analysis and visualization tools on this data

### Extra:
- [ ] Integrate script to align timestamps across NWB files based on first eyeblinks
- [x] Process raw data
  - [x] Parse CSC*.ncs data file
  - [x] Create `ElectricalSeries` types and add to `NWBFile`
  - [ ] ~~Verify that downsampled raw data matches given processed LFP and filtered and thresholded raw data matches processed given spike-thresholded data~~
- [x] ~~Modify/write script to perform downsampling and spike thresholding on raw data in NWB file~~

### Generalize:
- [ ] Acquire other Neuralynx data from this lab and make sure conversion works
- [ ] Acquire Neuralynx data from other labs
- [ ] Generalize Neuralynx conversion scripts