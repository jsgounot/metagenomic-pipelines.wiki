## Submitting reads

### Overview 

This page condense information to submit data on ENA (which is synchronized with SRA). You first need an ENA WebIn account. For CSB5 users, please ask for team's identifiers.

Submissions made through Webin are represented using a number of different metadata objects. Before submitting data to ENA, it is important to familiarise yourself with the ENA metadata model and what parts of your research project can be represented by which metadata objects. This will determine what you need to submit.

For example, a publication is typically associated with a `study (project)`, sequenced source material is represented using `samples`, and sequencing experiment details are captured by the `experiment` object.

Note that data files are also submitted by associating them with metadata objects. Sequence read data is associated with run objects while other data files are associated with analysis objects. The full metadata model with relationships between the different types of objects is illustrated below.

[ENA general guideline](https://ena-docs.readthedocs.io/en/latest/submit/general-guide/metadata.html)

### Metadata Model

* **Study**: A study (project) groups together data submitted to the archive and controls its release date. A study accession is typically used when citing data submitted to ENA. Note that all associated data and other objects are made public when the study is released.
* **Sample**: A sample contains information about the sequenced source material. Samples are associated with checklists, which define the fields used to annotate the samples. Samples are always associated with a taxon.
* **Experiment**: An experiment contains information about a sequencing experiment including library and instrument details.
* **Run**: A run is part of an experiment and refers to data files containing sequence reads.
* **Analysis**: An analysis contains secondary analysis results derived from sequence reads (e.g. a genome assembly),
* **Submission**: A submission contains submission actions to be performed by the archive. A submission can add more objects to the archive, update already submitted objects or make objects publicly available.

### Main portal

Login [here](https://www.ebi.ac.uk/ena/submit/webin/) to access WebIn portal. Check this before going further down.

### Major steps

1. Register your study
2. Register you samples
3. Upload and submit your data (fastq or other)

### Register your study

This is done through the WebIn portal and is pretty straightforward.

### Register your samples

ENA will offer you to generate a template to fill on the WebIn portal. The easiest is to download the minimum template ([ERC000011](https://www.ebi.ac.uk/ena/browser/view/ERC000011), this link is just a template description, go on the WebIn submission step to download the template). You will also need to identify one taxonomic ID for each of your sample, use [the tree viewer](https://www.ebi.ac.uk/ena/browser/view/408169?show=tax-tree) to explore what seems the most appropriate for your samples. [Read the specific guideline for this step](https://ena-docs.readthedocs.io/en/latest/faq/taxonomy.html#environmental-taxonomic-classifications). Fill the template and send it.

Note that just by registering your samples these will not be affiliated with a study or any data. The association of samples with a study happens in subsequent steps when you submit sequence data and point to your sample(s) from experiment object(s).

### Upload data (via ascp)

#### Before anything

You must upload data files into your private Webin file upload area at EMBL-EBI before you can submit the files through the Webin submission service. Here **upload** is as it says uploading your file (most likely read) to their temporary space, while **submit** is the process of linking your file(s) to one sample and project.

The most user-friendly approach is [Using Webin File Uploader](https://ena-docs.readthedocs.io/en/latest/submit/fileprep/upload.html?highlight=aspera#using-webin-file-uploader) but this approach asks you to transfer each file manually. This tutorial shows you how to send fastq batches using `aspera`, which is less user friendly, but much more convenient if your data are on a server and/or if you have a lot of files to send at once.

[ENA official documentation for aspera](https://ena-docs.readthedocs.io/en/latest/submit/fileprep/upload.html?highlight=aspera#using-aspera-ascp-command-line-program).

You will also need sequencing [metadata for each of your reads](https://ena-docs.readthedocs.io/en/latest/submit/reads/webin-cli.html#manifest-file), with some being constrained by specific values. These include  sequencing platform, instrument; insert size; library source, selection and strategy. When saved, reads will be linked to a `project` and `sample` you submitted before.

Note that uploaded data does not stay forever on their FTP server and will be removed (~ 2 months) if they stay still here too long. The fastq files will be automatically removed on FTP, after ENA submission is complete.


> The data upload areas are provided as a temporary place in which data
> are held while in transit. As such, they are neither intended nor
> suitable for any longer-term storage of data. Such storage is provided
> in ENA itself. Once in ENA, data can be released immediately following
> submission or can be held confidential prior to analysis and
> literature publication if required.
> 
> We expect any given data file to remain in a data upload area for no
> longer than 2 months before the instruction is given by the user to
> submit the file. While we attempt to remind users of this policy at
> the 2 months time point we reserve the right to routinely delete any
> data files that persist in them for more than 2 months.
> 
> We place no absolute limit within the 2-month period on the total
> volume of user data that may exist in a data upload area at any one
> time and are keen to accommodate the largest submissions where
> possible.

#### Preparing data

It might be a good idea to not work on the fastq file itself but on symlink to avoid stupids mistake like erasing the initial fastq files. 

```
ln -s /full/path/of/your/fastqs/*.fastq.gz /temporary/directory/
```
[Official file preparation guideline](https://ena-docs.readthedocs.io/en/latest/submit/fileprep/preparation.html). 

#### Create your md5 files (bash)

You should have the command `md5sum`.
```
for fname in /full/path/of/your/fastqs/*.fastq.gz
do 
if [ ! -f "$fname.md5" ]
then
	echo $fname
	md5=($(md5sum $fname))
	echo $md5 > $fname.md5
fi
done
```

This might take a while since `md5sum` needs to read each entire file once.

#### Creating files list

Create a text file containing the filename or full path of every fastq file and md5 file that you wish to upload:

```
ls -d /full/path/of/your/fastqs/*.fastq.gz > fileslist.txt
ls -d /full/path/of/your/md5/*.md5 >> fileslist.txt 
```

#### Installing ascp

Aspera `ascp` is a commercial file transfer protocol that may provide better transfer speeds than FTP. [Download the aspera CLI here](https://ena-docs.readthedocs.io/en/latest/submit/fileprep/upload.html#using-aspera-ascp-command-line-program). 

#### Upload data over ascp

Go to the folder where files are. One some server, you might need to create a screen to have a stable connection. Save the script below under `ena_submit.exp`  and if needed install `expect` on your terminal through apt. 

[Script is based on this](https://bergmanlab.uga.edu/automating-ascp-based-submission-of-ngs-data-to-ena-using-expect/). This is based on `ascp version 3.*`, does not work with version `4+`.

```
#!/usr/bin/expect
 
set fofn [lindex $argv 0]
set dropbox [lindex $argv 1]
set pass [lindex $argv 2]

set files [open $fofn]
set subs [read $files]

set direxist 0
set timeout -1
 
foreach line [split $subs \n] {
  if { "" != $line } {
    set seqfile [exec basename $line]
    set lst [split $line "/"]
    spawn ascp -QT -l200M $line $dropbox@webin.ebi.ac.uk:.
    expect "Password:"
    send "$pass\r"
    expect eof
	wait
	sleep 5
  }
}
```
You can then run the script like this using your Webin identifiers.

```
expect path/to/ena_submit.exp fileslist.txt Webin-ID Webin-Password
```
Wait that upload is completed.

#### Check your data

You can check the files are correctly uploaded checking directly on the FTP server using your WebIN identifiers and using the `webin.ebi.ac.uk` host name (with filezilla for example).

### Submit your reads

There are [different way to submit your reads](https://ena-docs.readthedocs.io/en/latest/submit/reads.html). The easy way is to submit a table using templates provided on the portal. Since this step require to link all metadata together, this will need some tuning on your side.

You might need to download sample information available on the WebIn portal in `Samples Report` / `Download all results` (under the search box). You can also check the uploaded files which are not submitted yet and available on the WebIn system under `Unsubmitted Files Report`.

ENA will send a warning email (to WebIn account's maintainers) if files are corrupt. Reupload corrupted files and correct md5 values [see this](https://ena-docs.readthedocs.io/en/latest/faq/runs.html#appendix-correcting-an-md5-value).

Once your files are processed (usually one to a couple of days), your files are directly available on the projectID webpage (if public). You're done!

## Submitting bins or MAGs

[Official documentation](https://ena-docs.readthedocs.io/en/latest/submit/assembly/metagenome.html).

Submitting bins or MAGs requires the [webin-cli](https://github.com/enasequence/webin-cli/releases/latest) tool. Note that ENA definition of a MAG differs a bit to usual definition. In there case a MAG is a dereplicated genome from a metagenomic study which show the highest level of quality and potential similarity with known genomes of a species ([see here](https://ena-docs.readthedocs.io/en/latest/submit/assembly/metagenome.html)). You most likely want to upload binned metagenome instead, you can find the [official guide here](https://ena-docs.readthedocs.io/en/latest/submit/assembly/metagenome/binned.html).

### Binned samples

You first need to create a sample for **each of your bin** which is derived from your original reads sample and contain taxonomic information of your MAG. The derived sample should also reference the environmental sample (the one you create for your reads) in its description like this: `This sample represents a metagenomic bin from the metagenomic sample ERSXXXXX`. The checklist for a classic binned metagenome sample can be found [here](https://www.ebi.ac.uk/ena/browser/view/ERC000050). 

For the taxonomic ID, you most likely need to provide an [environmental organism-level taxonomy](https://ena-docs.readthedocs.io/en/latest/faq/taxonomy.html#environmental-organism-level-taxonomy), unless you were able to isolate your MAG. This means that you need to register your sample like this: *uncultured mag_genus_name sp.* if you have the genus name. This identification must be with the most granular identification possible, up to Genus level, meaning that you should **not** specify the species. 

To check whether your submit correct taxonomic information, you can query the [ENA API](https://ena-docs.readthedocs.io/en/latest/faq/taxonomy.html#environmental-taxonomic-classifications) for taxonomic input. Here is an example of how to use it with python:

```python
import requests

def search_ena_api(name):
    name = name.replace(' ', '%20')
    url = f'https://www.ebi.ac.uk/ena/taxonomy/rest/suggest-for-submission/{name}'
    return  requests.get(url, headers={}, cookies={}, auth=()).json()
    
search_ena_api('uncultured Mitsuokella')    
```

This will also provide you the taxonomic ID. If you're not able to find your ID, you can check directly [on NCBI](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?name=uncultured+Mitsuokella+sp.).

