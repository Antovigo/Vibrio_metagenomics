# Meta-genomics result files

The most important files are in `C. Gene attribution/Results`:

* **d_labeled.tsv**: one row per variant per lineage per sample. Contains all the variants detected in each sample, and the associated frequency within the population. `tid` identifies the trajectory of a unique variant in one population. The `gen` column is the sample number (corresponding to about 6 weeks). The `week` number is the actual number of weeks the experiment has been running for -- the number of generations is about 800 times that.
* **v.tsv**: a simple list of all variants that reached the detection threshold, for each lineage. Use this for statistics about which variants were detected. `max_f` shows the maximum frequency reached by the variant in that population. The `gen`/`week` columns indicate when that variant was first detected.
