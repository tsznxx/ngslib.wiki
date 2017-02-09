# Bed Utilities

- wBedExtend.py: Extend Beds in Bed file.
- wBedUniq.py: Get unique Beds from Bed file.
- wBedToFasta.py: Fetch sequences for Beds in Bed file from Fasta file.
- wBedCmp.py: 

## Things you should know before starting

1. Bed related formats are "bed3", "bedgraph", "peak", "wig", "bed", "genebed" and the custom-defined [any](IO) format.
2. Bed related formats are 0-based. 

## **wBedExtend.py**: Extend bed items

Example: python wBedExtend.py -i test.bed -g mm9 -f bed -u 100 -d 100 -o test2.bed

<pre>
usage: wBedExtend.py [-h] -i input.bed [-f bed] [-g Genome] [-u upstream]
                     [-d downstream] [-o output.bed]

Extend Bed/GeneBed region to upstream and/or downstream.

Options:
  -h, --help            show this help message and exit
  -i input.bed, --input input.bed
                        Input file.
  -f bed, --format bed  Format of input file. Can be 'bed3', 'bedgraph',
                        'bed','peak','wig', 'sam2bed' or 'genepred'.
  -g Genome, --genome Genome
                        Genome version (hg19, mm10 .etc) or genome size file
                        with chrom and size in each line.
  -u upstream, --up upstream
                        bps extended to upstream. If minus, trim the 5' end.
  -d downstream, --down downstream
                        bps extended to downstream. If minus, trim the 3' end.
  -o output.bed, --output output.bed
                        Output file.

dependency ngslib
</pre>

## **wBedUniq.py**: Get unique Beds from Bed file.

Example: python wBedUniq.py -i test.bed -p bed -n p -o test_uniq.bed

<pre>
usage: wBedUniq.py [-h] -i sorted.bed [-f bed] [-n {p,c,n}] [-p prefix]
                   [-o output.bed]

Get unique Beds from a Bed file. Bed file should be sorted first.

Options:
  -h, --help            show this help message and exit
  -i sorted.bed, --input sorted.bed
                        Input file. Should be sorted. Can be 'stdin'.
  -f bed, --format bed  Format of input file. Default is 'bed'. Can be 'bed3',
                        'bedgraph', 'bed','peak','wig', 'sam2bed' or
                        'genepred'.
  -n {p,c,n}, --names {p,c,n}
                        'p': prefix_num,'c': collapse, id1;id2..., 'n':
                        number.
  -p prefix, --prefix prefix
                        Prefix of Bed names. Requires -n parameter.
  -o output.bed, --output output.bed
                        Output file. Default is stdout.

dependency ngslib
</pre>

## **wBedToFasta.py**: Get sequence from Fasta file.

Example: python wBedToFasta.py -i test.bed -g ~/Data/mm9/mm9.fa -f bed -l 80 -c u -o test.fa

<pre>
usage: wBedToFasta.py [-h] -i input.bed -g genome [-f bed] [-c {o,u,l}]
                      [-l linelength] [-o output.fa]

Fetch sequences for Bed file from genome file.

Options:
  -h, --help            show this help message and exit
  -i input.bed, --input input.bed
                        Input file. Can be 'stdin'.
  -g genome, --genome genome
                        Genome file.
  -f bed, --format bed  Format of input file. Default is 'bed'. Can be 'bed3',
                        'bedgraph', 'bed','peak','wig', 'sam2bed', 'any' or
                        'genepred'.
  -c {o,u,l}, --case {o,u,l}
                        o: original(default), u: uppercase, l: lowercase
  -l linelength, --linelen linelength
                        Bases in each line. Default is 100. 0 for unlimited
                        length.
  -o output.fa, --output output.fa
                        Output file. Default is 'stdout'.

dependency ngslib
</pre>