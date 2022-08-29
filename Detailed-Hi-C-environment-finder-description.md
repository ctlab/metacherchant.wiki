In the MetaCherchant was added possibility to build genomic environment of a nucleotide sequence using Hi-C pair reads. The implementation is based on [MetaCherchant, tool environment-finder](https://github.com/ctlab/metacherchant), [BWA](http://bio-bwa.sourceforge.net/bwa.shtml) and [SAMTOOLS](http://www.htslib.org/doc/samtools.html).

## Description ##

It is proposed to build genomic environment using Hi-C links in four stages:
1. Build genomic environment of a target nucleotide sequence using [MetaCherchant, tool environment-finder](https://github.com/ctlab/metacherchant).
After the end of analysis, metagenomic environment without Hi-C links is found. On the figure below, there is a schematic representation of the original genomic environment. Target contig are marked in red. Contigs included in the genomic environment are marked in blue. The other contigs have grey colour.
<img src="https://github.com/ctlab/metacherchant/blob/master/images/hiccontext_0_1.png" alt="Original genomic environment" width="650">

2. On the second step, pair of Hi-C reads, that extend the original genomic environment, will be found. For it will be found pair of Hi-C reads, in which one read is inside the original genomic environment and the other - outside the original environment. On the figure below, Hi-C links, which extend the original genomic environment, is shown as a red dotted line, all other Hi-C link have black colour.
<img src="https://github.com/ctlab/metacherchant/blob/master/images/hiccontext_2_1.png" alt="Hi-C links that extend original genomic environment" width="750">

3. On the third step, the genomic environment with Hi-C links will be build. The genomic environment around target genes and all Hi-C reads, found on the second step, will be constructed and will be joined into a single graph. It is possible with MetaCherchant multiple-metagenome mode. On the figure below, there is a schematic representation of the extended genomic environment. After the end of analysis, found metagenomic environment can be visualised using de Bruijn graph.
<img src="https://github.com/ctlab/metacherchant/blob/master/images/hiccontext_3_1.png" alt="Extended genomic environment" width="750">

4. On the last step all Hi-C reads will be mapped on the final graph. The result of this step is hic_map.txt file that can be used by [Bandage](https://github.com/Shostina/Bandage) to visualize Hi-C links in the de Bruijn graph. On the figure below, there is example of de Bruijn graph visualization with Hi-C links.
<img src="https://github.com/ctlab/metacherchant/blob/master/images/Salm_2_1.png" alt="Visualization of extended genomic environment" width="500">

## Implementation ##
Developed algorithm was implemented like bash script.
Project pipeline is shown in the picture below.
<img src="https://github.com/ctlab/metacherchant/blob/master/images/pipeline.png" alt="Pipeline">

Below is a detailed description of the implementation of these four steps:

1. To build original genomic environment [MetaCherchant.jar](https://github.com/ctlab/metacherchant/blob/master/out/metacherchant.jar) is used. 
The mandatory input files are:
* `$GENE_FILE.fasta` - a FASTA file with the target nucleotide sequences, for each of which a genomic environment will be built.
* `$READS_DIR/*.fasta` - files with metagenomic reads. FASTA and FASTQ formats are supported.

The output files are:
* `$WORK_DIR/output/1/merged/graph.gfa` - de Bruijn graph in GFA format for original genomic environment.
* `$WORK_DIR/output/1/merged/seqs.fasta` - list of contigs in FASTA format that is contains in de Bruijn graph.

2. To find pair of Hi-C reads, that extend the original genomic environment, BWA and Samtools tools are used. In this code, variables _seqs_, _hi_c_r1_ and _hi_c_r2_ are used. _hi_c_r1_ and _hi_c_r2_ contain path to two files, that contain pair of Hi-C reads. Expected that the i-th read in first file and the i-th read in second file constitute a read pair. _Seqs_ variable is the path to seqs.fasta file that was created in the first step. The result of this step is _selected_reads.fasta_ file that contains list of Hi-C reads. 

Using BWA tool we map all pair of Hi-C reads to contigs in graph de Bruijn that was constructed on the first step.
~~~
bwa index $seqs
bwa mem $seqs $hi_c_r1 $hi_c_r2 > all_hic_reads.sam
~~~
Using Samtools tool we find all pair of Hi-C reads pair of Hi-C reads, in which one read is inside the original genomic environment and the other - outside the original environment. It means that one read from pair is mapped to contig from original genomic environment and another read is not mapped to any contig from original environment.
~~~
samtools view -f 0x5 -F 0x908 -o filteredHiC_1.bam all_hic_reads.sam"
samtools view filteredHiC_1.bam | awk ' {print ">"1"\n"$10} ' -> selected_reads.fasta
~~~
The input files of this step are:
* `$HI-C_READS_DIR/*.fasta` - folder with two files(_hi_c_r1_ and _hi_c_r2_) with paired Hi-C reads. 
* `$WORK_DIR/output/1/merged/seqs.fasta` - FASTA file that was created in the first step.

The output file is `$WORK_DIR/1/selected_reads.fasta` that contains list of Hi-C read that extend original genomic environment.

3. To build Hi-C extended genomic environment [MetaCherchant.jar](https://github.com/ctlab/metacherchant/blob/master/out/metacherchant.jar) is used. In this step new input parameter _--hicseq_ is used. _--hicseq_ contains path to file with Hi-C reads that extend original genomic context. Genomic environment will be built around nucleotide sequences from _--hicseq_ file but this nucleotide sequences will not be separated into separate contigs (instead of nucleotide sequences from _--seq_ file).

The mandatory input files are:
* `$GENE_FILE.fasta` - a FASTA file with the target nucleotide sequences, for each of which a genomic environment will be built.
* `$READS_DIR/*.fasta` - files with metagenomic reads. FASTA and FASTQ formats are supported.
* `$WORK_DIR/1/selected_reads.fasta` - FASTA file that was created in the second step.

The output file is `$WORK_DIR/output/2/merged/graph.gfa` - de Bruijn graph in GFA format for Hi-C extended genomic environment.

4. To map all Hi-C reads on the final de Bruijn graph BWA and Samtools tools are used. In this code, variables _seqs_, _hi_c_r1 _and _hi_c_r2_ is used. _hi_c_r1_ and _hi_c_r2_ contains path to two files, that contain pair of Hi-C reads. _Seqs_ variable is the path to seqs.fasta file that was created in the third step. 

Using BWA tool we map all pair of Hi-C reads to contigs in graph de Bruijn that was constructed on the first step.
~~~
bwa index seqs.fasta
bwa mem seqs.fasta $hi_c_r1 $hi_c_r2 > filteredHiC_2.sam
~~~
Using Samtools we find all pair of Hi-C reads pair of Hi-C reads, in which both of reads are mapped to contigs two different from extended genomic environment (is built on the third step).
~~~
samtools view -f 1 -F 2060 -b -o filteredHiC_pair_map.bam filteredHiC_2.sam
samtools view filteredHiC_pair_map.bam | awk '($3!=$7 && $7!="=")' - > filtered_HiC_diff_chr.sam
~~~

The file filtered_HiC_diff_chr.sam contains pairs of contig, both of them connecte by Hi-C crosslink to each other. Python script `hic_map.py` calculate count of Hi-C crosslink between each pair of contigs and write result in file `hic_map.txt`. This file can be used in (Bandage)[https://github.com/Shostina/Bandage] to draw Hi-C crosslinks in the graph `$WORK_DIR/output/2/merged/graph.gfa`. 
~~~
python hic_map.py filtered_HiC_diff_chr.sam
~~~

The input files of this step are:
* `$HI-C_READS_DIR/*.fasta` - folder with two files(_hi_c_r1_ and _hi_c_r2_) with paired Hi-C reads. 
* `$WORK_DIR/output/2/merged/seqs.fasta` - FASTA file that was created in the third step.

The output file is `$WORK_DIR/output/2/hic_map.txt` - mapping Hi-C reads to the contigs. This file contains three columns: _Contig Id 1_, _Contig Id 2_, _Hi-C weight_ where _Hi-C weight_ is equal to count of Hi-C crosslink between this two contigs.

## Installation ##
You can clone github repository to get needed source from MetaCherchant repository
`git clone https://github.com/ctlab/metacherchant.git`
or just download three files:
* [metacherchant.jar](https://github.com/ctlab/metacherchant/blob/master/out/metacherchant.jar)
* [HiCEnvironmentFinder.sh](https://github.com/ctlab/metacherchant/blob/master/Hi-C_pipline/HiCEnvironmentFinder.sh)
* [hic_map.py](https://github.com/ctlab/metacherchant/blob/master/Hi-C_pipline/hic_map.py)

Besides you need to set the following prerequisites:
* JRE (>= 1.8 version) `conda install -c conda-forge openjdk=11`
* Python (>= 3.5 version) `conda install -c anaconda python=3.8`
* [BWA](http://bio-bwa.sourceforge.net/bwa.shtml) `conda install bwa`
* [Samtools](http://www.htslib.org/doc/samtools-view.html) `conda install -c bioconda samtools`
If you want to use Bandage to visualize de Bruijn graph with Hi-C crosslinks, you should built Bandage from [source code](https://github.com/Shostina/Bandage). This version wasn't released in the root branch https://github.com/rrwick/Bandage.

## Parameters of HiCEnvironmentFinder.sh script ##
* `--reads` - [Mandatory] list of all input files with metagenomic reads separated by space. FASTA and FASTQ formats are supported.
* `--seq`- [Mandatory] a FASTA file with the target nucleotide sequences, for each of which a genomic environment will be built.
* `--hi-c-r1` and `--hi-c-r2` - [Mandatory] two input files with paired Hi-C reads. This parameters assumes the i-th read in hic_R1.fastq and the i-th read in hic_R2.fastq constitute a read pair. FASTA and FASTQ formats are supported.
* `--work-dir` - [Mandatory] working directory with intermediate files, logs and output folder.
* `--metacherchant` - [Mandatory] path to metacherchant jar file.
* `--k` - [Optional] the size of k-mer used in de Bruijn graph. Default value is 31.
* `--coverage` - [Optional] the minimum coverage threshold for a k-mer to be included in the graph. Default value is 5.
* `--maxradius` - [Optional] maximum allowed distance between every k-mer and target gen. Default value is 100000.

## Output files ##
* `$WORK_DIR/output/1/merged/graph.gfa` - de Bruijn graph in GFA format for original genomic environment
* `$WORK_DIR/1/selected_reads.fasta` - Hi-C reads that extend the original genomic environment
* `$WORK_DIR/output/2/merged/graph.gfa` - de Bruijn graph in GFA format for extended genomic environment
* `$WORK_DIR/output/2/hic_map.txt` - mapping Hi-C reads to the contigs in the format: <contig id 1> <contig id 2> <Hi-C weight> where hi-c weight is equal to count of Hi-C crosslink between this two contigs.

## Usage example ##
**Prerequisites:**
* [InSilicoSeq](https://github.com/HadrienG/InSilicoSeq): `pip install InSilicoSeq`
* [Sim3C](https://github.com/cerebis/sim3C): `pip install --user git+https://github.com/cerebis/sim3C`

**Reads generation:**

Test based on generated WGS and Hi-C reads. Fragment of [Salmonella's genome](https://www.ncbi.nlm.nih.gov/nuccore/NC_003197.2) and [genome of Salmonella's plasmid pSLT](https://www.ncbi.nlm.nih.gov/nuccore/NC_003277.2) was used for reads generation.
The file [salmonella.fasta](https://github.com/ctlab/metacherchant/blob/master/Hi-C_pipline/example/Salmonella_source/salmonella.fasta) contains fragment of Salmonella's nucleotide sequences (~100 000 pair of nucleotide) and plasmid's nucleotide sequences (~100 000 pair of nucleotide).
* WGS readsets was generated by [InSilicoSeq](https://insilicoseq.readthedocs.io/en/latest/index.html) tool. Was generated 30 000 WGS read pairs.
`iss generate -p 8 -g salmonella.fasta --coverage exponential --model HiSeq -n 0.03M -o wgs_reads`.
* Hi-C readsets was generated by [sim3C](https://github.com/cerebis/sim3C) tool. Was generated 30 000 Hi-C read pairs.
`sim3C -n 30000 -l 126 --profile sim3c_profile.txt -m hic -e HpaII --convert salmonella.fasta hic.fastq`
* File hic.fastq should be separated to two fastq files (hic_R1.fastq and hic_R2.fastq) with pair of Hi-C reads. You can use for it bash script:
~~~
#!/bin/bash
paste - - - - - - - - < hic.fastq \
    | tee >(cut -f 1-4 | tr "\t" "\n" > hic_R1.fastq) \
    | cut -f 5-8 | tr "\t" "\n" > hic_R2.fastq
~~~
Folder [example](https://github.com/ctlab/metacherchant/tree/master/Hi-C_pipline/example) contains WGS and Hi-C read pairs, that was generated.

**The extended Hi-C environment construction:**

Folder [example](https://github.com/ctlab/metacherchant/blob/master/Hi-C_pipline/example/) contains WGS and Hi-C read pairs, that was generated for fragment of [Salmonella's genome](https://www.ncbi.nlm.nih.gov/nuccore/NC_003197.2) and [genome of Salmonella's pSLT plasmid](https://www.ncbi.nlm.nih.gov/nuccore/NC_003277.2). Salmonella contains pSLT plasmid so there are Hi-C links between this two genomes.

* [wgs_reads](https://github.com/ctlab/metacherchant/tree/wiki/Hi-C_pipline/example/wgs_reads) folder contains generated WGS reads.
* [hic_R1.fastq](https://github.com/ctlab/metacherchant/blob/master/Hi-C_pipline/example/hic_R1.fastq), [hic_R2.fastq](https://github.com/ctlab/metacherchant/blob/master/Hi-C_pipline/example/hic_R1.fastq) files contain generated Hi-C reads.
* [Seq.fasta](https://github.com/ctlab/metacherchant/blob/master/Hi-C_pipline/example/seq.fasta) file contains target gen from genome of plasmid.

Genomic environment with Hi-C links was constructed with [HiCEnvironmentFinder.sh](https://github.com/ctlab/metacherchant/blob/master/Hi-C_pipline/HiCEnvironmentFinder.sh) script:
~~~
./HiCEnvironmentFinder.sh --reads "example/wgs_reads/*.fastq" \
		--seq "example/seq.fasta" \
		--hi-c-r1 "example/hic_R1.fastq" \
		--hi-c-r2 "example/hic_R2.fastq" \
		--work-dir "example_work_dir" \
		--metacherchant "../out/metacherchant.jar" \
		--k 31 \
		--coverage 5 \
		--maxradius 100000
~~~
The following parameters were used:
k = 31,
coverage = 5,
maximum radius = 100 000.

**Results visualisation:**

The obtained genomic environment can be visualized in [Bandage](https://github.com/Shostina/Bandage).
The original context contains only genome of plasmid because source gen is from plasmid's genome. The extended Hi-C context contains genome of plasmid and genome of Salmonella, because there are Hi-C links between plasmid’s and bacteria's genomes. ["1/merged/graph.gfa"](https://github.com/ctlab/metacherchant/blob/master/Hi-C_pipline/example_work_dir/output/1/merged/graph.gfa) file contains de Bruijn graph for original context. ["2/merged/graph.gfa"](https://github.com/ctlab/metacherchant/blob/master/Hi-C_pipline/example_work_dir/output/2/merged/graph.gfa) file contains de Bruijn graph for extended Hi-C context. ["2/hic_map.txt"](https://github.com/ctlab/metacherchant/blob/master/Hi-C_pipline/example_work_dir/2/hic_map.txt) contains list of contig pairs that have Hi-C links.

<img src="https://github.com/ctlab/metacherchant/blob/master/images/Salm_ex.png" alt="Salmonella example" width="500">

**To visualize a graph in Bandage with Hi-C crosslinks, you should do the following steps:**
1. Load [final de Brijne graph](https://github.com/ctlab/metacherchant/blob/master/Hi-C_pipline/example_work_dir/output/2/merged/graph.gfa) in the Bandage:

<img src="https://github.com/ctlab/metacherchant/blob/master/images/Bandage_1.png" alt="bandage 1 step" width="300">

2. Load [Hi-C mapping file](https://github.com/ctlab/metacherchant/blob/master/Hi-C_pipline/example_work_dir/2/hic_map.txt) in theBandage:

<img src="https://github.com/ctlab/metacherchant/blob/master/images/Bandage_2.png" alt="bandage 1 step" width="300">

3. Change settings if you want. For example, was chosen Hi-C edge inclusion filter = "All Hi-C edges between component" (Tools -> Settings -> Hi-C Settings):

<img src="https://github.com/ctlab/metacherchant/blob/master/images/Bandage_3.png" alt="bandage 1 step" width="500">

4. Push "Draw graph" button: 

<img src="https://github.com/ctlab/metacherchant/blob/master/images/Bandage_4.png" alt="bandage 1 step" width="1100">

## Citation

If you use MetaCherchant to build genomic environment with Hi-C crosslinks in your research, please cite the following publication:
Иванов А.Б., Шостина А.Д. Разработка методов построения и визуализации геномного контекста с учетом Hi-C связей в метагеномных данных//Сборник тезисов докладов конгресса молодых ученых. Электронное издание. – СПб: Университет ИТМО - 2022 (Тезисы)

## Contact

Please report any problems directly to the GitHub [issue tracker](https://github.com/ctlab/metacherchant/issues).<br/>
Also, you can send your feedback to [shostina77@gmail.com](mailto:shostina77@gmail.com) or [abivanov@itmo.ru](mailto:abivanov@itmo.ru).


## License

The MIT License (MIT)
