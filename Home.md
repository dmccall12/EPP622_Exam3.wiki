The first thing I did was download my raw data to a special folder and then determine how many reads I had in my file using the wc -l command and then divide that number by 4.

```
mkdir 1_raw_data
cd 1_raw_data

cp /pickett_shared/teaching/EPP622_Fall2022/raw_data/citrus_test2/microcitrus_australasica_nanopore.4.fastq .

echo $(cat microcitrus_australasica_nanopore.4.fastq | wc -l)/4|bc
        253650
```

Next, I wanted to look at the longqc of my data but unfortunately, I could not resolve an error that was occurring. So I moved forward with my genome assemblies since I was pretty confident in my data already. First I used flye version 2.9.1-b1780 to assembly my genome. I created a script using nano with the following conditions: nano-raw was used due to guppy having not been called and having a relatively high error rate, -g setting the genome size at 26m, -t setting the # of threads I would use at 40, --scaffold turning scaffolding on, and lastly -o my output file name.

```
mkdir 3_flye
cd 3_flye

ln -s ../1_raw_data/microcitrus_australasica_nanopore.4.fastq

conda install flye
flye -v
"2.9.1-b1780"

screen -S Flye_Assembly
nano flye_assembly.qsh
        flye \
                --nano-raw microcitrus_australasica_nanopore.4.fastq \
                -g 26m \
                -t 40 \
                --scaffold \
                -o microcitrus_australasica_chr4_onp_assembled \
                >& flye_output.txt
```

After finishing with flye, I moved on to assembling with smartdenovo. In the command -p was the prefix which I set to be citrus_smartdenovo, -c was set at 1 according to the manual/documentation, -t was set at 40 to speed up the assembly, and then my input file which was converted to a .mak file type. This assembly was run on smartdenovo version 3.0

```
mkdir 4_smartdenovo
cd 4_smartdenovo

ln -s ../1_raw_data/microcitrus_australasica_nanopore.4.fastq

/pickett_shared/software/smartdenovo/smartdenovo.pl -p citrus_smartdenovo -c 1 -t 40 microcitrus_australasica_nanopore.4.fastq > citrus_smartdenovo.mak
make -f citrus_smartdenovo.mak

smartdenovo version 3.0
```

After completing both my assemblies, I used bbmap to determine the scaffold and contig statistics. I had to load java in conjuction with bbmap. No additional options were specified with bbmap.

```
mkdir 5_bbmap
cd 5_bbmap

ln -s ../3_flye/microcitrus_australasica_chr4_onp_assembled/assembly.fasta
ln -s ../4_smartdenovo/citrus_smartdenovo.dmo.cns

spack load /wgx2dcw

/sphinx_local/software/bbmap/stats.sh -Xmx20g \
        in=assembly.fasta \
        > microcitrus_australasica_chr4_onp_flye.stats.txt

/sphinx_local/software/bbmap/stats.sh -Xmx20g \
        in=citrus_smartdenovo.dmo.cns \
        > microcitrus_australasica_chr4_onp_smartdenovo.stats.txt
```

Lastly, I ran BUSCO version 5.3.2 on both of my assemblies. The options set were as follows: -i for input file was given my fasta file from flye and .cns file from smartdenovo, -m was set to genome since that is what I assembled, -l was set to embryophyta since the genome is from a plant, -c for cores was set at 20 to make it run faster, and -o for output file name was set with a descriptive title.

```
mkdir 6_busco
cd 6_busco/

ln -s /pickett_shared/teaching/EPP622_Fall2022/analysis_test3/dmccall7/3_flye/microcitrus_australasica_chr4_onp_assembled/assembly.fasta
ln -s ../4_smartdenovo/citrus_smartdenovo.dmo.cns

screen -S Busco_citrus

conda activate busco
busco --version
BUSCO 5.3.2
	Dependencies and versions:
        hmmsearch: 3.1
        metaeuk: 6.a5d39d9


busco \
       	-i assembly.fasta \
        -m genome \
        -l embryophyta   \
        -c 20 \
        -o microcitrus_australasica_chr4_flye_assembly.BUSCO

busco \
       	-i citrus_smartdenovo.dmo.cns  \
        -m genome \
        -l embryophyta   \
        -c 20 \
        -o microcitrus_australasica_chr4_smartdenovo_assembly.BUSCO
```