# Funannotate container

Singularity containers are popular in science as they make it easy to reproduce an analysis. The container is a complete (lite) operating system, with all the required software and dependencies. You can run a container from a folder in your system and this folder then becomes the root (/) of the container while it is running. You can grab containers that other people have made from shub. Or you can make your own. See https://singularity.lbl.gov/ for details.

[Tom Harrop](https://github.com/TomHarrop) in Otago has kindly made a container for the fungal annotation pipeline Funannotate. It is particularly devilish to install, so using this container will save time, and also allows you to run funannotate in the cloud or on Massey servers without having to install the entire pipeline and its dependencies.

For those who think this page is TLTR. Two quirks to be aware of:
+ Genemark requires users to register to get a key (every 400 days), so you will need to download that and put it in your home drive before running funannotate.
+ I couldn't get the funannotate database to download onto the server (probably due to some firewall). I got around this by downloading a database locally and then scp-ing that to the server.
+ I couldn't get the funannotate container to deviate from its default path to the database (Although you can try by changing the  FUNANNOTATE_DB variable or setting it using the -d option). I got around this by setting the database in the same folder as my container and calling it 'funannotate_db'.

## First step is to install Singularity

You can find details on how to do this here:
https://sylabs.io/guides/3.0/user-guide/installation.html

### install dependencies
```ssh
sudo apt-get update && sudo apt-get install -y \
    build-essential \
    libssl-dev \
    uuid-dev \
    libgpgme11-dev \
    squashfs-tools \
    libseccomp-dev \
    pkg-config
```

### install GO 
This is the programing language which singularity is built with.

```ssh
export VERSION=1.13.7 OS=linux ARCH=amd64 && \
    wget https://dl.google.com/go/go$VERSION.$OS-$ARCH.tar.gz && \
    sudo tar -C /usr/local -xzvf go$VERSION.$OS-$ARCH.tar.gz && \
    rm go$VERSION.$OS-$ARCH.tar.gz
```
### setup GO environment
```ssh
echo 'export GOPATH=${HOME}/go' >> ~/.bashrc && \
    echo 'export PATH=/usr/local/go/bin:${PATH}:${GOPATH}/bin' >> ~/.bashrc && \
    source ~/.bashrc
```

### install dep for dependency resolution
```ssh
go get -u github.com/golang/dep/cmd/dep
```
### install the 3.5.2 release (latest stable version at time of installation)
+ check for the latest version on the [release page](https://github.com/sylabs/singularity/releases)
+ change the VERSION in the code block below to reflect the version you are installing

```ssh
wget "https://github.com/sylabs/singularity/releases/download/v3.5.2/singularity-3.5.2.tar.gz"
export VERSION=3.5.2 && # adjust this as necessary \
    mkdir -p $GOPATH/src/github.com/sylabs && \
    cd $GOPATH/src/github.com/sylabs && \
    wget https://github.com/sylabs/singularity/releases/download/v${VERSION}/singularity-${VERSION}.tar.gz && \
    tar -xzf singularity-${VERSION}.tar.gz && \
    cd ./singularity && \
    ./mconfig
cd builddir
make
```

## To run Tom's Funannotate container:
You can see details of the container Tom built on his [github page](https://github.com/TomHarrop/funannotate-singularity). Check which is the latest stable version.

### grab the container from shub
```ssh
singularity pull shub://TomHarrop/funannotate-singularity:funannotate_1.7.4
```
### Genemark requires users to register for a licence key. <<<< MANUAL STEP that might need updating!!!!
+ get licence from http://exon.gatech.edu/GeneMark/license_download.cgi 
+ put it into the home directory before starting
```ssh
cp gm_key_64 ~/.gm_key
```

### Setup databases to run funannotate.
I could not get the databases to download to the server. I got around this by running funannotate locally on my desktop and then copying that to my data folder in the server.

I did this on my desktop by running a singularity shell with funannotate (interactive) and then running the funannotate setup.

```ssh
singularity shell funannotate-singularity_funannotate_1.7.4.sif
```
inside the container, run the setup. Note in order to be compatible with the container you must keep the default database name 'funannotate_db'. (You will see a 'Singularity >' prompt)
```
funannotate setup -d funannotate_db
```
Then copy the funannotate_db folder to your server if needed using scp.

### running funannotate
Once you have had a play around with running some funannotate commands on the singularity shell. I found it easiest to set the container to run scripts for each species using the exec command. Note that each time you run the container, it was best to re-run setup and add the funannotate_db location into the path (to ensure that funannotate could find your databases - it doesn't download them if it can find the folder already there). 

To set up on the server, I had a directory with my funannotate_db, the funannotate sif file from Tom, and a 'species' directory with a folder for each species containing the genome in fasta format and a script to run funannotate on it (which I called <species_name.fun>, see below for example script). I ran the files using a command like below:

```ssh
singularity exec funannotate-singularity_funannotate_1.7.4.sif ./species/E.elymi_E757/E.elymi_E757.fun

```

Example script:
+ note that the 'funannotate sort' command annoyed me as it got rid of useful information. It sorted the fasta file by sequence size and then renamed the sequences contig_1, contig_2..... Where possible I used an awk command instead to get rid of everything after the first space in the header line and it seems to have shortened the name enough for Funannotate to be happy without losing contig name info. (Note this only works if the initial part of the name is unique and less than 16 characters).
+ change the export command to reflect the location of your funannotate_db folder

```ssh
# open funannotate in the main dir (root for singularity)
# run following script for each species
# change species information at the top of the script

#!usr/bin/bash

# set species information
SPECIES=E.amarillans_E4668
LIB=Eam_consensi.fa
SP_NAME='"Epichloe amarillans"'
ISOLATE=E4668

echo "species = $SPECIES"
echo "repeat-mask library = $LIB"
echo "species name = $SP_NAME"
echo "isolate = $ISOLATE"

# move into species folder
cd species/$SPECIES

# setup funannoate so it knows where all the up-to-date databases are
funannotate setup -d ../../funannotate_db
export  FUNANNOTATE_DB=<path_to_funannotate_db>

# clean the fasta file (remove short sequences <500bp and duplicates)
funannotate clean -i $SPECIES.fa -o $SPECIES.clean.fa

# arrange sequences by size and re-name as scaffold_1, scaffold_2 .. etc (I used the awk command below instead)
funannotate sort -i $SPECIES.clean.fa -o $SPECIES.short.fa

# shorten fasta header names if you don't want to use the sort command above 
# (this only works for space delimited header with a unique and short - less than 16 character - first word)
# awk '{gsub(">{.}*s", $2); print $1 }' $SPECIES.clean.fa > $SPECIES.short.fa

# softmask fasta file using close relative library
funannotate mask -i $SPECIES.short.fa -o $SPECIES.masked.fa -m repeatmasker -l ../../Epichloe_repeats_libs/$LIB --cpus 20

# predict genes
# note that using the unix variable $SP_NAME would not work within the funannotate command. Put it in manually.
funannotate predict -i $SPECIES.masked.fa --species "Epichloe amarillans" --isolate $ISOLATE -o $SPECIES_genes --cpus 20

```



