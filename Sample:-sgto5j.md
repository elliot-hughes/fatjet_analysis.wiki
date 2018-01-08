`sgto5j` are signal samples describing RPV gluinos decaying to 5 quarks.

# Issues
* `sg350to5j` miniAOD: The published dataset thinks there are ~200k events, but there are only ~100k in the EOS area. Presumably this is because Ali deleted and then reran. Without renaming or changing the CMSSW configuration file, this will put the new files in the same dataset. It's usually better to rename the dataset (by appending a "_v1" or something in the CRAB configuration file) before rerunning.
   * miniAOD name: `/Sg350To5J/agarabag-miniaod_sg350to5j_moriond17_cutht500-c25660a1db7b69b092e620682f3b66ea/USER`
* `sg500to5j` miniAOD: It's fine, but was there a reason Ali made ~1M events?