
A brief overview of how we've been polishing genomes and checking them out...

## Alignment 

The first step is to align sequencing reads to the new genome. We need a sorted
 `.bam` file for this, so pipe the output of `bwa` into `samtools sort`.

```sh
bwa index [ref].fa
bwa mem -M -t [nproc]  [ref].fa R1.fq R2.fq| samtools sort -@ [nproc] -o [ref]_ali.bam
```

Note, you may want to remove reads with `MQ < 40` or some other filtering steps to include only good reads in the polishing step

## Depth summary

Having the remapped reads is a good chance to look for any weirdness in the
assembly. Missemblies or multi-copy regions that are truncated often turn up as
regions of unusually high or low coverage. We can look for such patterns using 
[mosdepth](https://github.com/brentp/mosdepth) to count the coverage quickyl.
Here I calculate the depth in 500bp windows, creasting output files that start
with 'polishing'.

```sh
mosdepth -t [nproc] -n -b500  polishing [ref]_ali.bam 
```
## Plot depths

These files make it quick and easy to generate a per-chomosome/sacffold depth
chart with R and ggplot2.

```r
library(ggplot2)
dp <- read.table("polishing.regions.bed.gz", col.names=c("chrom", "start", "end", "DP"))
ggplot(dp, aes(start, DP)) + geom_step() + facet_wrap(chrom ~ ., scales="free")
```

If you find any un-explained spikes or dips you can write out a subset of the
file to look at exactly what is in the suspect regions. Here I'll just get the non-mito
regions with very high depth.

```r
suss <- dp[(dp$DP > 500) & dp$chrom != "mtDNA"),]
write.table(suss, 
            quote=FALSE, row.names=FALSE, col.names=FALSE, sep="\t",
            file="suspect.bed")
```
`bedtools` will then extract only the suspect sequences

```
bedtools getfasta -fi [ref].fa -bed suspect.bed > suspect_regions.fa
```

You could also use `bedtools nuc` to see if the suspect regions are AT-rich, or,
if you had locations of genes `bedtools intersect` to investiate where affected 
regions include genes.

## Polish

OK, presuming you are happy with the results of the coverage plots, we can get
on to polishing. I have asked it only to fix SNPS and indels as it will
otherwise try to perform local rerrangements and otehr stuff that short reads
are just not cut out for. Adding `--changes` gives you a record of exactly what
was changed, which is essential to report and useful to look at.

```
java -jar [path/to/pilon.jar] --fix snps,indels --changes --output polished --genome ref.fa --frag ali.bam
```

That should make a file called polished.fa which contains your new genome, and `polished.changes` with a record 
all the alterations.

## QC

It's always good to now check out the polishing has done what you think it shold (improved the 
base-level quality of the assembly). We have mainly done this by sending them to Carolyn to 
check them out. Your could also align well-characterised gene models to the polished genome
and ensure there aren't too many in-frame stops or frame-shifts.

## Excluding suspect regions

If you conclude the regoins you identify as being suspect should not be polished, you can exclude them from the pilon run. Because pilon only takes a list of "regions" (chrom:start=end) that _should_ be polished as input, this can be a bit tricky to do. Here's how I do it, starting from the bed file of suspect regoins `suss.bed`.


We first want to make the complement of the regions in the bed file, and do that we need to file with chromosome sizes. I actually had a summer student work on a script for this back at ASU, so than Abigail for this one (and blame her trainer for the issues in the code...)


```python
import sys
from Bio import SeqIO 

def main():
    """Represent a reference genome as a dictionary of chromosome names 
    and chromosome lengths for the purpose of using the dictionary to 
    create windows of non-overlapping genomic regions to run the software 
    accuMUlate in parallel. 
    Usage: 
        $python2 dictionary_converter.py [reference_genome.fasta]
    """  
    try: 
        file_input=sys.argv[1] 
    except IndexError: 
        print("Usage: dictionary_converter.py [file.fasta]")     
        sys.exit(1) 

    with open(sys.argv[1]) as file_input:
        records=SeqIO.parse(file_input, "fasta")
        fasta=[(x.id,len(x)) for x in records]
        if len(fasta)==0:
            raise RuntimeError("could not extract fasta records from file, check file format")
            sys.exit(1)
        for pair in fasta:
            print "{}\t{}".format(*pair)
        sys.exit(0)

    
if __name__ == "__main__":
    main()

```

We will use this to create a `.sizes` flie and bedtools to make teh compliment

```sh
dictionary_converter.py [ref].fasta > [ref].sizes
bedtools complement -i suss.bed -g [ref].sizes > include.bed
```

Now we just need to convert the bed intervals to "regions". Here is a script for that 

```python
#!/usr/bin/env python

import sys

def bed_to_region(bed_line):
    chrom, start, end = bed_line.strip().split()
    try:
        #regions are 1-based, so push the start in one
        new_start = int(start)+1
    except ValueError:
        sys.exit("Second coloumn of bed doesn't look like an number\n:\t", 
                 bed_line)        
                
    return("{}:{}-{}\n".format(chrom, int(start)+1, end))


if __name__ == "__main__":
    try:
        infile = sys.argv[1]
    except IndexError:
        sys.exit("Usage: bam_to_region.py [in.bed] > out.regions")
    for L in open(infile):
        sys.stdout.write(bed_to_region(L))
    sys.exit(0)
````

```sh
bed_to_region.py include.bed > include.regions
```

Now you can add the argument `--targets include.regoins` to the pilon run and only target the non-suspect regions.

