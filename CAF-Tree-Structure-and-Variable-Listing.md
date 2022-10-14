CAF structure is given by the StandardRecord. The list/definition below is based on SBNDCODE v09_53_02. 
Any contribution or update to this page is appreciated

# TotalPOT
Exposure to the beam in units of Protons on Target (POT). 

# Reconstruction tree (recTree: rec)

It has reconstructed objects

## Header Branch (rec.hdr)
The header branch is called "hdr." It contains information helpful in identifying the slice and event.
 
|Type|Variable Name|Short description|
| ------------- | ------------- |-----|
|unsigned int   | run      | run number|
|unsigned int   | subrun   | subrun number|
|unsigned int   | evt      | ART event number |
|unsigned short |subevt    | slice number within spill |
|bool           |ismc      | data or MC?  True if MC|
|    |  fno | |
|    |  ngenevt  | |
| double   |  pot | Number of protons on target|
|    | mctype  | |
|    |  det | |
|    |  first_in_subrun | |
|    |  first_in_file | |
|    |  proc  | | 
|    |  cluster | |
|    |  nbnbinfo | |
|    |  nnumiinfo | |
|    |  husk  | | 

## Reconstructed variables (reco)


# Metadata directory 
  It contains the metadata tree with ARTDAQ info
|Tyoe|Value|Short description|
| ------------- | ------------- |-----|
| key     | ARTDAQ_CORE_DIR                                                    | to be filled|
| value   | /cvmfs/larsoft.opensciencegrid.org/products/artdaq_core/[VERSION]  | to be filled|
     
# TotalEvents
Number of generated neutrino events 