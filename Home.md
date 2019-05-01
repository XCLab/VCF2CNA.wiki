VCF2CNA WIKI

# Mandatory Arguments
FileName: file to Analyze
FilePath: path to FileName
OutputDirectory: path to store results

# Optional Arguments
-VcfOrder: Order of paired VCF File (TN or NT). default="TN"
-DiploidChr: Chromosome used to normalize genome. default="-1")
-StartChr: Start of chr segment on diploid chr to normalize result. default="-1"
-EndChr: End of chr segment on diploid chr to normalize results default="-1"
-Median: Median Normal Coverage default="-1"
-MinSf: Minimum Scale Factor default="0.50"
-MaxSf: Maximum Scale Factor default="1.50"
-XminSf: Minimum X Scale Factor default="0.25"
-XmaxSf: Maximum X Scale Factor default="1.50"
-R_Loc: Path to R Program default=""
-R_ScriptLoc: Path to RScript Program default=""