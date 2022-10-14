CAF structure is given by the StandardRecord. The list/definition below is based on SBNDCODE v09_53_02. 
Any contribution or update to this page is appreciated

# TotalPOT
Exposure to the beam in units of Protons on Target (POT). 

# Reconstruction tree (recTree: rec)

It has reconstructed objects

## Header Branch (rec.hdr)
The header branch is called "hdr." It contains information helpful in identifying the slice and event.
 
|Type|Variable Name|Short description|
| ------------- | --------------- |-----|
|unsigned int   | run             | run number|
|unsigned int   | subrun          | subrun number|
|unsigned int   | evt             | ART event number |
|unsigned short | subevt          | slice number within spill |
|bool           | ismc            | data or MC?  True if MC|
|unsigned int   | fno             | |
|unsigned int   | ngenevt         |  |
|float          | pot             | Number of protons on target|
|int            | mctype          | |
|int            | det             | |
|bool           | first_in_subrun | |
|bool           | first_in_file   | |
|int            | proc            | | 
|int            | cluster         | |
|long int       | nbnbinfo        | |
|int            | nnumiinfo       | |
|long int       | husk            | | 

## Reconstruction branch (rec.reco)

### Tracks (rec.reco.trk)
|Type|Variable Name|Short description|
| ------------- | --------------- |-----|
|               | producer  | |
|               | npts | |
|               | len | |
|               |costh | |
|               | phi | |
|               | dir.[x,y,z]| |
|               | dir_end.[x,y,z] | |
|               | start.[x,y,z] | |
|               | end.[x,y,z] | |
|               | ID | |
|               | chi2pid| |
|               | calo | |
|               | bestplane | |

#### MCS (rec.reco.trk.mcs)
|Type|Variable Name|Short description|
| - | --------------- |-----|
| |fwdP_[muon,pion,kaon,proton] | |
| |fwdP_err_[muon, pion,kaon,proton] | |
| |bwdP_[muon, pion,kaon,proton] | |
| |bwdP_err_[muon, pion,kaon,proton] | |
| |is_bwd_[muon, pion,kaon,proton] | |

#### Range (rec.reco.trk.rangeP)
|Type|Variable Name|Short description|
| ------------- | --------------- |-----|
| |rangeP_[muon,pion,proton] | |

#### Truth (rec.reco.trk.truth)
|Type|Variable Name|Short description|
| ------------- | --------------- |-----|
| | visEintrk| |
| | eff| |
| | eff_cryo| |
| | pur| |

### Showers (rec.reco.shw)

### Stubs (rec.reco.stub)

## Truth Branch (rec.mc)
Slice/Truth Matching

### Neutrino (rec.reco.nu)

### PRTL (rec.reco.prtl)

Truth matching of the slice to a neutrino interaction. 

## Slice Branch (rec.slc)
The slice branch stores variables resulting from the slicer module. 

## Fake reco Branch (rec.fake_reco)

## True particles Branch (rec.true_particles)

## Hits on the Cosmic Ray Tagger branch (rec.crt_tracks)

## Tracks in the Cosmic Ray Tagger Branch (rec.)

# Metadata directory 
  It contains the metadata tree with ARTDAQ info
|Tyoe|Value|Short description|
| ------------- | ------------- |-----|
| key     | ARTDAQ_CORE_DIR                                                    | to be filled|
| value   | /cvmfs/larsoft.opensciencegrid.org/products/artdaq_core/[VERSION]  | to be filled|
     
# TotalEvents
Number of generated neutrino events 