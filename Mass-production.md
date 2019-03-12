We run the simulation of neutrino events for possible GRAND sites (hot-spots) on ForHLRI (fh1) at KIT. 
Therefore, we used the neutrino events produced on sps as json files via irods to the fh1. For the signal calculation we use Radio Morphing. The computation of the voltage traces are performed with the common treatment chain.

The resulting data for each run are uploaded to irods and in parallel we store a temporary backup in qc8087/radiomorphing/examples/data/. 

Each events is stored as a single **tgz-file**, containing 

* electric fields traces (a#.trace), 
* voltage traces (out_#.dat), 
* antenna positions simulates in a separate file (antpos.dat), 

and a **new json file** Eventtag.voltage.json, containg the shower informations and additional parameters for any further analysis. 

The folder structure, based on the event information, is build up like this: Latitude-Longitude_in_deg/showerenergy_in_eV/zenith_in_deg-GRAND/azimuth_in_deg-GRAND/, example: La40_Lo85/E1e+19/Z87/A-24/