`sgto5j` are signal samples describing RPV gluinos decaying to 5 quarks.

# Issues
* `sg350to5j`: The published dataset thinks there are ~200k events, but there are only ~100k in the EOS area. Presumably this is because Ali deleted and then re-ran. Without renaming or changing the CMSSW configuration file, this will put the new files in the same dataset. It's usually better to rename the dataset (by appending a "_v1" or something in the CRAB configuration file) before re-running.