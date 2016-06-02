# TODO

* Write up the page for concepts covering all the formula
*  Create and ensure unit tests pass
*  Implement mash priors
*  Fixes on deepdish
 *  Fix compression type and level for pandas interface via deepdish. Currently these options are ignored.
*  Properly implement input with summary statistics
 *  Customized priors
 *  Possibly the correct \hat{V} calculations (need to write out the equations)
*  Completely implement input parameter check
 *  e.g. when sumstats is used, error=ulvr, analys=sep and no permutation
*  Fix Issue 1 and 2
*  Implement recursive parser in dict2map() function

# Done
*  Implement penalty to null model
*  Consolidate output and clean up the interface somewhat
 *  Allow append mode in deepdish.io.save().
*  Refactor codes, move away from snakemake
