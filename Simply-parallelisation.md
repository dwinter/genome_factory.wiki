                                                                                                                                                                             
This page demonstrates how to do embarrassingly parallel projects in R and unix.                                                                                             
                                                                                                                                                                             
# Parallel in R                                                                                                                                                              
                                                                                                                                                                             
The easiest way I know of to run analyses in parallel in R is the `parallel` package, which comes installed with recent versions of R. There are lots of complex ways to manage particular clusters in R, but the easiest way to do simple paraelleisation is `mclapply`.                                                                      
                                                                                                                                                                             
Let's consider a simple function that takes a DNA sequence and calculates teh GC content (...or i this case returns a random number...).                                     
                                                                                                                                                                             
We start by defininig the functoin to use in a single case. To make the                                                                                                      
parrelisation clearer, I'm going to have the function sleep for 3 seconds before                                                                                             
returning a number                                                                                                                                                           
                                                                                                                                                                             
```r                                                                                                                                                                         
library("parallel")                                                                                                                                                          
simulation <- function(chromosome){                                                                                                                                          
    Sys.sleep(3)                                                                                                                                                             
    return( runif(1))                                                                                                                                                        
}                                                                                                                                                                            
                                                                                                                                                                             
simulation("chr1")                                                                                                                                                           
```                                                                                                                                                                          
                                                                                                                                                                             
```sh                                                                                                                                                                        
[1] 0.8674398                                                                                                                                                                
```                                                                                                                                                                          
                                                                                                                                                                             
Now, imagine we want to run this for all 7 chromosomes in an Epichloe assembly                                                                                               
(always 7...). We could use lapply or a for loop to iterate over all                                                                                                         
chromosomes. (Starting by making the                                                                                                                                         
                                                                                                                                                                             
                                                                                                                                                                             
```r                                                                                                                                                                         
chrom_names <- paste0("Chr", 1:7)                                                                                                                                            
chrom_names                                                                                                                                                                  
```                                                                                                                                                                          
                                                                                                                                                                             
```sh                                                                                                                                                                        
[1] "Chr1" "Chr2" "Chr3" "Chr4" "Chr5" "Chr6" "Chr7"                                                                                                                         
```