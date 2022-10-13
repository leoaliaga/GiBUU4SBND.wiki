# CAF Tree Structure and Variable Listing

CAF structure is given by the StandardRecord. The list/definition below is based on SBNDCODE v09_53_02_e20. Any contribution or update to this page is appreciated

## Header Branch (rec.hdr)

The header branch is called "hdr."  It contains information helpful in identifying the slice and event.

|_.Type|_.Variable Name|_.Short description|
|unsigned int   | run      | run number|
|unsigned int   | subrun   | subrun number|
|unsigned int   |ntotchan  | Total number of channels in the region of the detector used for analysis by subrun|

## test Leo