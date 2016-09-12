The cache measurement tool generates multiple reports in a CSV and HTML files.

The central file is called : report-operations.html or report-operations.csv

It contains all the metrics that were calculated. The other reports are a subset of the central report sorted and filtered with different criteria.

The best way to read the produced report CSV files is to open them with Microsoft Excel or an equivalent spreadsheet program.

Once opened, here are potential ways to read the report :
 
## Finding where cache brings the most time saved per byte of allocation

Sort on the column : MS_SAVED_PER_BYTE

Note : this is only valid if the size of every result was measured.
  
## Finding where the application would get the most cache hits

Sort on the column : MAX_THEORIC_CACHE_HIT_COUNT
 
## Finding the slowest operation on your system

Sort on the column : AVERAGE_CALL_DURATION_IN_MS
 
## Finding the most frequent operation on your system

Sort on the column : CALL_COUNT
 
## Comparing theory vs practice on cache hits

Sort on the column : CACHE_EFFECTIVENESS_VS_THEORY_PERCENTAGE
 
## Evaluating how often caching is enabled for an operation 

Sort on the column : CACHE_ENABLED_CALL_PERCENTAGE
 
## Finding which operation generates the largest results in bytes

Sort on the column : AVERAGE_RESULT_SIZE_IN_BYTES
 
## Find what is the suggested cache allocation for each operation based on the defined limits

Sort on the column : CACHE_ALLOCATION_IN_BYTES
