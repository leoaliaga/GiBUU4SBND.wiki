h1. CAF Tree Structure and Variable Listing

The StandardRecord structure that makes up CAFs is documented on "the usual NOvA doxygen pages":http://nusoft.fnal.gov/nova/novasoft/doxygen/html/classcaf_1_1StandardRecord.html

There is also a version available covering StandardRecord only, and with less clutter, which you may prefer. As "html":http://nusoft.fnal.gov/nova/novasoft/cafdox/html/classcaf_1_1StandardRecord.html or "pdf":http://nusoft.fnal.gov/nova/novasoft/cafdox/caf_refman.pdf

The text below is extremely out of date, and is retained just in case there's a useful nugget buried in there somewhere. The doxygen-based sources above stays up-to-date automatically. If you have some contribution that would improve the StandardRecord documentation, please feel free to commit a fix in doxygen format directly to svn.

{{toc}}

h2. Header Branch (rec.hdr)

The header branch is called "hdr."  It contains information helpful in identifying the slice and event.

|_.Type|_.Variable Name|_.Short description|
|unsigned int   | run      | run number|
|unsigned int   | subrun   | subrun number|
|unsigned int   |ntotchan  | Total number of channels in the region of the detector used for analysis by subrun|