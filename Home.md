[FlowChart](https://github.com/XCLab/VCF2CNA/blob/master/Figure1_flowchart.pdf "ALT TEXT")


## Mandatory Arguments
|Argument       | Description               |
|---------------|---------------------------|
|FileName       | File to Analyze           |
|FilePath       | Path to FileName          |
|OutputDirectory| Path to store results     |

## Optional Arguments

|Argument       | Description                      | Default|
|---------------|----------------------------------|--------|
|VcfOrder       | Tumor/Normal TN or NT            | TN     |
|Diploid Chr    | Chromosome used for normalization| -1     |      
|StartChr       | Start location on Diploid Chr    | -1     |
|EndChr         | End location on Diploid Chr      | -1     |
|Median         | Median Normal Coverage           | -1     |
|MinSf          | Minimum Scale Factor             | 0.50   | 
|MaxSf          | Maximum Scale Factor             | 1.50   | 
|XminSf         | Minimum X Scale Factor           | 0.25   |
|XmaxSf         | Maximum X Scale Factor           | 1.50   |
|R_Loc          | Path to R Program                | ""     |
|R_ScriptLoc    | Path to RScript Program          | ""     |