Lots of long-running tasks that we do are ['embarrassingly parallel'](https://en.wikipedia.org/wiki/Embarrassingly_parallel)· That is to say, we run lots of small tasks one after the other, and there is no way for the results of one of these sub-tasks to influence each other. Think, for instance, about calling SNPs or calculating GC-content. Results on one chromosome of one of our assemblies do not influence results calculated from another chromosome, so we could run things many times quicker if we analysed each chromosome separately in parallel. 

This page demonstrates how to do embarrassingly parallel projects in R and unix.

# Parallel in R

The easiest way I know of to run analyses in parallel in R is the `parallel` package, which comes installed with recent versions of R. There are lots of complex ways to manage cluster formats in R, but the easiest way to do simple parallelisation is `mclapply`.

Let's consider a simple function that takes a DNA sequence and calculates the GC content (...or in this case returns a random number...).

We start by defining the function to use in a single case. To make the parallelisation clearer, I'm going to have the function sleep for 3 seconds before returning a number and the chromosome name. When you want to sticth together lots of little answers into one big one, it's a good idea to return a list of values, including the input paramters for the function (so you can tell which run a given result comes from when it get's put back together).

```r
library("parallel")
simulation <- function(chromosome){
    Sys.sleep(3)
    return( list(chrom=chromosome, value=runif(1)))
}

simulation("chr1")
```

```sh
$chrom
[1] "chr1"

$value
[1] 0.1271393
```

Now, imagine we want to run this for all 7 chromosomes in an Epichloe assembly (always 7...). We could use lapply or a for loop to iterate over all chromosomes. Starting by making the vector of chromosome names to use an inputs for the loop:


```r
chrom_names <- paste0("Chr", 1:7)
chrom_names
```

```sh
[1] "Chr1" "Chr2" "Chr3" "Chr4" "Chr5" "Chr6" "Chr7"
```

With these names, we could use `lapply` to run one analysis per chromosome. Recall, the elements in the first argument to lapply are passed to `FUN`.

```r
system.time(
 res <- lapply(chrom_names, FUN=simulation)
)
```

```sh
 user  system elapsed 
  0.003   0.000  21.022 
```

So... it worked but it took 7 x 3 = 21secs. Think what you could do with the extra time you'd save running them all at once! `mcalapply` is a replacement for lapply that can run all the little tasks in lapply in parallel. 

```r
system.time(
  res <- mclapply(chrom_names, FUN=simulation, mc.cores=7)
)
```
```sh
   user  system elapsed 
  0.012   0.038   3.013 
```

With mclapply it runs in three seconds. You still want to tidy this up and make a `data.frame`, here using `rbind` and `do.call`

```r
library(dplyr)
res_df <- bind_rows(res)
knitr::kable(res_df)
```

|chrom |     value|
|:-----|---------:|
|Chr1  | 0.7098586|
|Chr2  | 0.3862151|
|Chr3  | 0.1579931|
|Chr4  | 0.6514550|
|Chr5  | 0.6241980|
|Chr6  | 0.5952373|
|Chr7  | 0.9308169|

## Getting tricky in R

Sometime you may want to run quite complex analyses or simulations in R, that make much more than one input parameter. This can still be done with mclapply. You just need to first create a list of input parameters. Consider a new function with three inputs



```r
complex_sim <- function(n, mean, variance){
    #simulate lots of stuff
    Sys.sleep(3)
    return( list(n = n, mean = mean, var = variance, result = runif(1)))
}

complex_sim(10, 1, 0.1)
```

```sh
$n
[1] 10

$mean
[1] 1

$var
[1] 0.1

$result
[1] 0.1158213
```


To run this with several difference paramters values, first create a list of lists, each with the values for one run:


```r
run_parms <- list( 
   run_A = list( n = 10, mean =1, variance =0.01), 
   run_B = list( n = 10, mean =5, variance =0.01), 
   run_C = list( n = 10, mean =1, variance =0.1)
)
```
Then mclapply over this list, making use of `do.call` to pass each sub-list to the simulation function. 


```
res <- mclapply(run_parms, function(params) do.call(complex_sim, params), mc.cores=3)
knitr::kable(bind_rows(res))
```

|  n| mean|  var|    result|
|--:|----:|----:|---------:|
| 10|    1| 0.01| 0.3917331|
| 10|    5| 0.01| 0.5824784|
| 10|    1| 0.10| 0.7387391|

If the first line is confusing, remember do.call passes a list of arguement to a function. You could write this out a little longer as

```r
run_one_sim <- function(arg_list){
  do.call(complex_sim, arg_list)
}
res <- mclapply(run_parms, run_one_sim, mc.cores=3)
```

