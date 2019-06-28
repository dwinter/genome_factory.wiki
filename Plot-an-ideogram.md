One nice way of visualizing our genomes is to plot "ideograms" with the whole chromosome show and various features highlighted. Here's how I do this with ggplot. 

**NOTE** a lot of this kind of abusing ggplot's syntax and mode of operatoin to do something it is not really designed for. It's entirely possible ther are better ways to do this... this is just my one. 

# Gather your data

The first step is to get all of your data in the right shape. In this case I assume you have..
* a `genome.sizes` file, tab seprated with columns for chromosome and length
* a bed file with the AT-rich intervals (`AT-rich.bed`)
* a tabular file with the locations of genes-of-interest (maybe a bed file with gene names as a column)

# Make a plot

I am going to bulid the plot up in layers, trying to make it clear what happens in each ste

## Just the chromosomes

First just plot the chromosomes. We want a white box with a black outline for each one, so we will use geom_rect, setting 'y' to some arbitrary number and using `facet_wrap` to prevent over-plotting of the chromosomes:

```r
library(ggplot)
source("lib/Utils.R") #this repo
chrom_lens  <- read.table("genome.sizes", col.names=c("chrom", "len"))
ggplot() + geom_rect(data=chrom_lens, aes(xmin=0, xmax=len, ymin=-1, ymax=1), colour="black", fill="white") + 
          facet_wrap(~chrom, ncol=4)
```

## Now the AT-rich regions

Now let's add rectangles for every AT-rich region on top of the chromosomes. I like steelblue for AT-rich regions:

```r
AT <- read_bed("AT_rich.bed")
ggplot() + geom_rect(data=chrom_lens, aes(xmin=0, xmax=len, ymin=-1, ymax=1), colour="black", fill="white") + 
           geom_rect(data=AT, aes(xmin=start, xmax=end, ymin=-0.95, ymax=0.95), fill="steelblue")  +
           facet_wrap(~chrom, ncol=4)
```

## Add some genes

Often we want these plots to show the location of particular genes or a class of genes. Here i am using a table of genes that looks something like this

```r
head(avr)
```
```sh
       chrom   start     end         name lin_spec
1  Vef_alb_1 1812008 1812367 FKW77_008133    FALSE
2  Vef_alb_1 2170006 2170683 FKW77_009347    FALSE
3 Vef_alb_12 1029000 1030925 FKW77_004679    FALSE
4 Vef_alb_12 1610550 1611866 FKW77_007318    FALSE
5 Vef_alb_14 1427013 1427660 FKW77_006605    FALSE
6 Vef_alb_15  931931  932325 FKW77_004197     TRUE
```
To plot the locations fo these genes we can use geom_label and geom_point (or just oen of thos if you'd prefer)

```r
ggplot() + geom_rect(data=chrom_lens, aes(xmin=0, xmax=len, ymin=-1, ymax=1), colour="black", fill="white") + 
           geom_rect(data=AT, aes(xmin=start, xmax=end, ymin=-0.95, ymax=0.95), fill="steelblue")  +
           geom_label_repel(data=avr, aes(x=(start+end)/2, y=1.5, label=name)) + 
           geom_point(data=avr, aes(x=(start+end)/2, y=1.5)) + 
           facet_wrap(~chrom, ncol=4) +
```
#Make it pretty

So, thats the plot, but it could be made a lot prettier. Here are some basic styling additions 

```r
ggplot() + geom_rect(data=chrom_lens, aes(xmin=0, xmax=len, ymin=-1, ymax=1), colour="black", fill="white") + 
           geom_rect(data=AT, aes(xmin=start, xmax=end, ymin=-0.98, ymax=0.98), fill="steelblue")  +
           #geom_label_repel(data=avr, aes(x=(start+end)/2, y=1.5, label=name), nudge_y=1) + 
           geom_point(data=SM, aes(x=start, y=2), colour="forestgreen") +
           geom_text(data=cnames, aes(x=1.2e6, y=-1.7, label=cname)) +
           geom_point(data=eff, aes(x=(start+end)/2, y=1.5)) + 
           facet_wrap(~chrom, ncol=4) + 
           scale_x_continuous("Position (Mb)", label=function(x) x/1e6) + 
           scale_y_continuous(limits=c(-2,5)) +
           theme_minimal() +
           theme(legend.position = "none",
              panel.spacing = unit(2, "pt"),
              panel.grid = element_blank(),
              axis.title.y = element_blank(),
              axis.text.y = element_blank(),
              axis.ticks.y  = element_blank(),
              strip.text = element_blank()

           )