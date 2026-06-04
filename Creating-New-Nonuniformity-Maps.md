From time to time, you will need to update the maps to reflect the latest data from SBND. The key thing to note is which run the data is from and which generation is used to produce the data. 

1. We first need to extract data using samweb through this link: (https://sbnsoftware.github.io/sbn/sbnprod_wiki/sample#how-to-access-the-samples).

Depending on what the calibration group wants, you might want to navigate to the SBND MC or the SBND DATA section. Once you find which datasample you want, you select the calib ntuple file type and copy the samweb definition associated with it. 


What the terminologies on the website mean:

* BNB - Booster Neutrino Beam, so the data contains neutrino beam data
* Light  - refers to the trigger configuration, meaning we save events where the PDS triggered (as opposed to the CRT or something else). 
* Narrow Bunch - a special study where the BNB proton bunch was narrowed (thus reducing the spread of neutrino arrival times) for the timing group.
The "dev" samples are some small ranges of data we've declared are open to analyzers for development purposes. 
* Unblinded - Just means full sample
* Fixed Dev - means it's a defined range,
* Rolling Dev - means it's a fixed fraction that grows with data taking (so we can study time dependence). We are just taking a fraction of events from each DAQ run, regardless of the run length
* Intime Dev - LArTPCs are very slow detectors. Particles move macroscopic distances in ~ns while we read out the detector over milliseconds. Before and after the detector starts reading out, i.e., when it's triggered, there are cosmics raining down on SBND. Some of these will be "in time" with the event, i.e., as we are waiting for the particle tracks from the neutrino interaction to drift to the anode, cosmics tracks will show up and get drifted towards the anodes too. Others will be "out of time" if they created a track in the time before the trigger or after our defined acceptance window. However a cosmic that makes a track near the anode outside the acceptance window might reach the anode before the tracks from the neutrino if its ionization electrons are closer, just due to the time it takes everything to drift across the detector volume. So both intime and out of time are important for getting a background estimate

For further explanation, check this slide: https://sbn-docdb.fnal.gov/cgi-bin/sso/RetrieveFile?docid=44638&filename=20251202_twester_run2_defs.pdf&version=1

If you specifically care about Gen 1 and Gen 2 samples, here is a neatly organised place to find them instead of on the SBND website

Gen 1 Samples : [SBND Generation 1 Analysis Sample List](https://docs.google.com/document/d/1oODQpwODFhpfk7zSfVG0x_YllFt5TLsWsUGJIKAqoGI/edit?usp=sharing)

Gen 2 Samples : [SBND Generation 2 Analysis Sample List](https://docs.google.com/document/d/1lOnvP7gMBJFHt85zKisvpGartl4eIAAlwhTWlxGs9QI/edit?usp=sharing)

2. Now go into the GPVM terminal (remember to source your container and setup first because these definitions are accessible within SBND) and then preferably go to /exp/sbnd/app/users/kshiba/YZ_NonUniformity/srcs/yz_calib_sbnd/input_files (or wherever you have chosen to clone the repo to as long as you can enter /input_files) and then make a new folder with a name suitable for you to remember what production/run/gen sample is inside.


3. Now type this into the terminal: samweb -e sbnd list-files "defname:**_data_SBND2026A_gen2_BNB-Run1_v10_14_02_02_histreco2_sbnd_**"
Insert whatever samweb file name you copied into the _**bold and italicised**_ section.


This will spit out a ton of root file names on the terminal. 

4. Copy one of the root files it spits out and then put this line into the terminal: samweb -e sbnd locate-file __****hist_reco2_data_EventBuilder5_p2_art1_run18313_4_strmBNBLight_20250310T223831-04f59051-af70-9b83-12e2-aff0895efb70.root****__

Once again, put the root files into the ****__italicised and bolded__**** section.
You should get something like this: 

dcache:/pnfs/sbn/data_add/sbn_nd/poms_production/data/SBND2026A/v10_14_02_02/gen2_BNB-Run1/calib/bnblight/04

5. Copy the path and then remove /04 or whatever iteration of the file address you got cause you want the whole thing, not just that specific file location.


6.  Now type  this into terminal: 

find /pnfs/sbn/data_add/sbn_nd/poms_production/data/SBND2026A/v10_14_02_02/gen2_BNB-Run1/calib/
bnblight/ -name "hist_*.root" > _**nameoffileyouwanttogive.txt**_

7. Go to file_handling.cpp and then to this section
<img width="1694" height="1082" alt="image" src="https://github.com/user-attachments/assets/35a12582-eec4-47a8-af63-e867b3c22395" />

And then modify the input name and what that input name should open. The file path should be the filepath of the txt file you just created.

Also make sure the getOutputNameYZ function also has a corresponding output name and location.

8. Now just run your root on src as usual.


Now, one extra thing to note is that you will have to change the hardcoded electron lifetime values in file_handler.cpp every time you are using a different run or devsample. You need to ask the person in charge of electron lifetimes to give you the value. 

You can also find the electron lifetime value for that run (if it’s a simulation) by looking into sbndcode and track down which reco2 fcl used for producing the dataset you are using and try to find lines something like this -
[https://github.com/SBNSoftware/sbndcode/blob/44eea48842defc7f9d21c89b7f0fb8f317883[…]standard/reco/detector_variations/reco2_data_elifetime_35ms.fcl](https://github.com/SBNSoftware/sbndcode/blob/44eea48842defc7f9d21c89b7f0fb8f3178837e0/sbndcode/JobConfigurations/standard/reco/detector_variations/reco2_data_elifetime_35ms.fcl#L9C1-L9C59)
Which tells you the electron lifetime.
