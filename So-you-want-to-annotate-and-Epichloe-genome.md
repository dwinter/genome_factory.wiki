

## Step zero: finish the genome, get funannotate installed.

Annotation is not a trivial step, and re-doing annotation is a real pain. So be
sure to finalized and polish your genome sequence before you get on with any
annotations. 

Once you have a genome, install [funannotate](https://github.com/nextgenusfs/funannotate/).

I had a great deal of issues with container-ized installs, so I just when an
installed everything locally on my computer.  It worked, so for now `ssh` 
into my computer to run this stuff.


## Transcript assembly (if you have RNAseq data)


### Align to RNA to reference 
If you have RNAseq data, align it to the reference genome. I have used `STAR`
for this. First creating an index then aligning.

```sh
 STAR --runThreadN [ncpu] \\
      --runMode genomeGenerate \\
      --genomeDir [genome_name] \\
      --genomeFastaFiles [reference.fasta]

./STAR --runThreadN [ncpu] \\
       --genomeDir [genome_name] \\
       --readFilesIn [comma,seperated,list,of,files.fastq.gzip]
       --readFilesCommand [zcat #or whatever you need to read fq files]
       --outSAMstrandField intronMotif \\ #required for cufflinks on unstranded
       --outFileNamePrefix [something] \\
```

This will generate a .sam file, which will need to be sorted and bina-rized


```sh
samtools sort -@ [ncpu] -o [sample_aligned_sorted].bam [STAR_ali].sam
```

I have always run these on the servers, because they take a while and I'd rather
have my computer's CPUs for something else.

### Generate a set of transcripts

I have use `cufflinks` to generate the transcript assemblies in the past. It may
make sense to move to [stringtie](http://ccb.jhu.edu/software/stringtie/)., but
I haven't yet done so.

```sh
cufflinks -p 10 [aligned_sorted].bam -o [output/] \\
          --library-type  fr-firststrand  \\
          -I 5000 

```

The "library type" field refers to the kind of RNAseq library produced
(stranded, PE v SE etc). There is a pretty good [summary of these
here](http://onetipperday.sterding.com/2012/07/how-to-tell-which-library-type-to-use.html).


`-I 3000` sets the _maximum_ size of an intron. If you leave this to the defaul
value you will get stupidly long introns for a fungal genome (this could even
be made shorter, but 3kb seems to work).


## Register a Bioproject and Biosample w/ NCBI 

Annotation will be a lot easier to get on to NCBI is you start out knowing what
the "locus tag" (the unqiue ID shared by all genes in a given genome assembly)
will be before you start. (Ask me how I know...). So _before_ you do any
annotating be sure to register a Bioproject with the NCBI submission portal. 

Creating a new Bioproject is automatic, and requires only that you know the
species and strain of the organism that you are sequencing. A Bioproject should
be linked to a Biosample (an ID for a single biolgical sample, in this case the
isolate used in the study), be sure to get correct information on "isolation
source"( which is the grass species for us) and strain identifiers.



## Mask repeats (badly)

`funannotate` wants to soft-mask out transposons and the like to make it easier
to find ORFs.  We have been working with Alex Suh to do a better job on
annotating the repeats for downestream analysis. But for this step we just need
to do a decent job of masking out repeat. `funannotate mask`  can automate this
process, something like this.


```sh
funannotate mask --cpus 10 -i [ref].fasta  \\
                  -l /opt/shared_data/[repeat_libs].fasta \\
                  -o masked.fasta
```

## Predict genes

Now it's time to do some prediction. This is the time to get the species, strain
and locus tag sorted so everything downstream inherits a sensible name.

[Check out the docs here](https://funannotate.readthedocs.io/en/latest/predict.html). This is an
example of a command to run.

```sh
funannotate predict -i [ref_masked].fasta                    \\
                    -o [annotation_dir]                      \\
                    -s ["Species name"]                      \\
                    -name [NCBI_LOCUS_TAG]                   \\
                    --strain [strainID]                      \\
                    --rna_bam [STAR_align.bam]               \\
                    --transcript_alignments [cufflinks].gtf  \\
                    --protein_evidence [proteins].faa        \\               
                    --busco_db sordariomycetes               \\    
                    --cpus [ncpu]

```

You may get a message about PASA gene models, I haven't been able to get this to
work well. But we seem to do find without this step.

## Add some functional annotation

There are a few steps that are best done online (I'm not downloading the whole
interproscan database...). `funannotate remote` can download IPS hits


### IPS for domain annotations

Interproscan is the most important source of "generic" annotations, it is also
the one that takes longest to run. This could well run for a few days. I have
found it occasionally stalls out on a few "dead" links to the servers. It is
safe to cancel and restart a run in this case (it won't try to run each gene
again).

```sh
funannotate remote -i [input_dir] -m interproscan -e [email]

```

### Antismash for reasonable secondary metabolite annotation.

Note this sends jobs to a server, 

```sh
antismash -c [CPUS]                          \\
          --taxon fungi                      \\
          --smcogs                           \\
          --cassis                           \\
          --asf                              \\
          --outputfolder [antismash-data/]   \\
            [annotatoin_dir]/predict_results/Epichloe_festucae.gbk
```

### Secreted proteins

`funannotate` can call signalP for us, but we also want to send the small
secreted proteins to effectorP to test if they might be effectors. Run `signalP`
on the proteins we got from the `predict` phase.

```sh
 signalp [annot_dir]/predict_results/[species].proteins.fa > signalP_result.tsv
```

`signalP` right one line per protein, we need a list of only those proteins that
are predicted to be secreted.. so we get to look up awk/grep syntax


```sh
grep -v "^#" signalP_result.tsv | awk  '$10 == "Y" {print $1}'  > secreted.list
```

Now we want to get only the short ones. I wrote a script for this. Not the most
beautiful level of documentation... Trainees avert you eyes...

```python
#!/usr/bin/env python

import sys
from Bio import SeqIO


def get_ids(fname):
    """ """
    return( [ L.strip() for L in open(fname).readlines()] )

def get_recs(seqs, id_list, max_len, out_handle = sys.stdout):
    to_write = (r for r in recs if r.id in id_list and len(r) <= max_len)
    n = SeqIO.write(to_write, out_handle, "fasta")
    return(n)

if __name__ == "__main__":
    try:
        seq_file, id_file, max_len =  sys.argv[1:]
    except ValueError:
        print("Usage get_fasta_subset.py [seq.fa] [secreted.list] [size_limit]")
        sys.exit(1)
    recs = SeqIO.parse(seq_file, "fasta")
    ids = get_ids(id_file)
    n = get_recs(recs, ids, int(max_len))
    sys.stderr.write("Wrote {} records\n".format(n))
    sys.exit(0)

```

Using this script (named `get_ssp.py`) you can grab a fasta file with only the
short secreted proteins.

```sh
get_ssps.py [annot-dir]/predict_results/[species].proteins.fa secreted.list 200 > putative_ssp.faa

```

If you want, you can use the [web version of EffectorP](http://effectorp.csiro.au/) to 
get predictions. I have made an R package to automate it and turn the results
into the sort of table funannotate wants. You can install it from here: https://github.com/dwinter/reffectorP

```R
effectorP_tab <- effectorP("putative_ssp.fa", version="2", fasta=FALSE)
knitr::kable(head(effectorP_tab))
```

```sh

|#Identifier                    |Prediction   | Probability|
|:------------------------------|:------------|-----------:|
|Eel732_000059-T1 Eel732_000059 |Effector     |       0.725|
|Eel732_000066-T1 Eel732_000066 |Effector     |       0.846|
|Eel732_000093-T1 Eel732_000093 |Effector     |       1.000|
|Eel732_000189-T1 Eel732_000189 |Effector     |       0.991|
|Eel732_000246-T1 Eel732_000246 |Effector     |       0.977|
|Eel732_000287-T1 Eel732_000287 |Non-effector |       0.549|
```

`funanno_table` will convert the effectorP output into a three column file that
`funannote` can make use of


```R
to_write <- funanno_table(effectorP_tab)

write.table(to_write,  
            quote = FALSE, 
            row.names = FALSE, 
            col.names = FALSE, 
            sep="\t", 
            "annotation_effectorP.txt"
)
```

### Make a submission template

Before we can run the final annotation steps, we need to set up a template file
that will contain the assembly and annotation info on NCBI. Again, it's much
easier if you do this before running the annotation, so get along to 
https://submit.ncbi.nlm.nih.gov/genbank/template/submission/ and fill in the
forms. Note, you will need Bioproject and Biosample IDs you set up at the start.

## Put it all together. 


OK, you should have gathered all your functional annotation now. Time to make a
file and get it to NCBI (and more importantly to start doing some biology!). 



```sh
funannotate annotate -i annotation_dir                 \\
                     -s "Species name"                 \\
                     --strain [strainID]               \\
                     --busco_db sordariomycetes        \\
                     --cpus [ncpu]                     \\
                     --sbt template.sbt                \\ #NCBI template
                     --a annotation-effectorP.txt      \\ #custom for effectorP
                     --antismash antiSMASH_out.gbk     \\ #GenBank file                     
```

You will get a note about Genes2Products. Please do submit the names in 
`Gene2Products.new-names-passed.txt` [to this
repository](https://github.com/nextgenusfs/gene2product). It's a good way of
giving back to the developers of funannotate and the community. You may find you
need to fix or delete a few names that don't match NCBI expectations.

The results are stored in the  `annotate_results` directory. The most important
of these are probably the gff3 file with transcrip locations on the reference
genome and `[species].annotations.txt` which includes all the functional
annotation data in a nice rectangular table. `species.sqn` is the file the needs
to be submitted to the NCBI.

## What next?

### Get genomes in better databases

Once the files go public, you can contact the help email at `Ensembl fungi` and
`FungiDB` to let them know new annotated genomes for these species are
available. Both databases are keen to include Epichloe genomes, and usually we
need to do is give them the unique IDs for the genome seqeunces so they can be
included in the next release of their repsective websites.

### Call orthologs

Very often we want to know what our proteins are orthologous to in other
species. I have used `proteinortho5` for this. (Note funannotate can do this,[
but hard-codes many of the variables, leading to the identification of many
ancient-duplicates, which are not very interesting for within-genus analyses).

A basic usage goes something like this 

```sh
proteinortho5.pl -project=[project_name] \\
                 -cpus=[ncpu]            \\
                 -clean                  \\
                 -e=1e-10                \\
                 -identity=70            \\
                 -cov=65                  \\
                 [prot_spp1.faa] [prot_spp2.faa] [port_spp3.faa] ...
```

The most useful file from this is [project_name].proteinortho which is a
one-line-per-orthology-group table.


Often, it's useful to be able to genes to an orthology group through a lookup
file or simlar. Here is little R code to turn these into three-column files
with one line per gene (useful, for instance, for mergeing RNAseq read-counts
between species).


```r
library(stringr)

flatten_ortho <- function(spp_col, ortho_col, spp_name){
    keepers <- !grepl("\\*", spp_col) # asterisk means no gene for this spp
    genes <- spp_col[keepers]
    og <- ortho_col[keepers]
    n <- str_count(genes, ",") + 1
    if (any(n > 1)){ #some orthos with more than one copy
        genes <- unlist(str_split(genes, ","))
        og <- rep(og,n)
    }
    data.frame( ortho_group = og, gene_id = genes, spp = spp_name)
}

process_ortho_file <- function(ortho_df){
    group <- sprintf("og_%04d", 1:nrow(ortho_df))
    spp_cols <- 4:ncol(ortho_df)
    good_gene <- which((ortho_df$V1 == ortho_df$V2) & (ortho_df$V2 == length(spp_cols)))[1]
    spp_names <- sapply(str_split(ortho_df[good_gene,spp_cols], "_"), "[[", 1) #hard-coded as locus tag!
    per_gene <- lapply(4:ncol(ortho_df), function(i) {
          flatten_ortho(ortho_df[,i], ortho_col = group, spp_name = spp_names[[i-3]])
    })
    do.call(rbind.data.frame, per_gene)
}

> ortho_table <- read.table("all_ortho.proteinortho", stringsAsFactors=FALSE)
> knitr::kable(head(process_ortho_file(ortho_table)))
```

Producing in this case 

```sh

|ortho_group |gene_id       |spp |
|:-----------|:-------------|:---|
|og_0001     |Fl1_007003-T1 |Fl1 |
|og_0002     |Fl1_005592-T1 |Fl1 |
|og_0003     |Fl1_007006-T1 |Fl1 |
|og_0004     |Fl1_007008-T1 |Fl1 |
|og_0005     |Fl1_007009-T1 |Fl1 |
|og_0006     |Fl1_006256-T1 |Fl1 |

```

Not that the species column is based on the idea that your genes are called
something like LOCUS-TAG_00001.