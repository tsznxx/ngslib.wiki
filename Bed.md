# Bed

- **[Bed format](http://genome.ucsc.edu/FAQ/FAQformat.html#format1)** provides a flexible way to define the data lines that are displayed in an annotation track. 
- **Bed** has three required fields and 9 optional fields. For computation convenience, we usually use Bed3, Bed6 and Bed12 indicate Bed with different number of fields.

**Structure of Bed and its derived classes:**
<table align='center'><tr><td>
[[https://github.com/username/repository/blob/master/img/octocat.png|alt=octocat]]
</td></tr></table>

# Bed3

- **Bed3** is the simplest format for chromosome regions. It requires at least 3 fields: chrom, start and stop.
- **Bed3** format has 0-based coordinates, [start,stop).

Definition of **Bed3** class:

<pre><code>class Bed3:
    ''' Definition of Bed3 class. '''
  10 lines:     def __init__(self, x):---------------------------------------------------------------------------------------------------
   3 lines:     def __str__(self):-------------------------------------------------------------------------------------------------------
   3 lines:     def allFields(self):-----------------------------------------------------------------------------------------------------
   3 lines:     def length(self):--------------------------------------------------------------------------------------------------------
   5 lines:     def isOverlap(self, B):--------------------------------------------------------------------------------------------------
   3 lines:     def distance(self, B):---------------------------------------------------------------------------------------------------
  13 lines:     def __add__(self, B):----------------------------------------------------------------------------------------------------
   3 lines:     def __cmp__(self,B):-----------------------------------------------------------------------------------------------------
  25 lines:     def extend(self,up = 0,down = 0, genome = None):-------------------------------------------------------------------------
  12 lines:     def getBIN(self):--------------------------------------------------------------------------------------------------------
   3 lines:     def swap(self):----------------------------------------------------------------------------------------------------------
  28 lines:     def testBoundary(self,genome=None):--------------------------------------------------------------------------------------
</code></pre>

<b>Example:</b> Create Bed3 instances

<pre><code>&gt; tbed = Bed3(["chr1", 100, 200])
&gt; print "tbed:\\n",tbed
&gt; tbed2 = Bed3("chr1\\t100\\t200\\t0.5")
&gt; print "tbed2:\\n", tbed2
&gt; print "tbed2 with all fields:\\n",tbed2.allFields()
</code></pre>
Output:
<pre>
tbed1:
chr1  100  200
tbed2:
chr1  100  200
tbed2 with all fields:
chr1  100  200  0.5
</pre>

<b>Example:</b> Extend Bed3
<pre><code>&gt; print tbed2.extend(50, 50)
&gt; print tbed2.extend(-20,-20)
</code></pre>
Output:
<pre>
chr1  50  250
chr1  120  180
</pre>

<b>Example:</b> compare two Bed instances
<pre><code>&gt; if tbed > tbed2:
     print "tbed > tbed2"
     lst = [tbed, tbed2]
 else:
     print "tbed <= tbed2"
     lst = [tbed2, tbed]
&gt; print "Before sort:\\n", lst
&gt; lst.sort()
&gt; print "After sort:\\n", lst
</code></pre>
Output:
<pre>
tbed <= tbed2
Before sort:
chr1    100     200 chr1        50      200
After sort:
chr1    50      200 chr1        100     200
</pre>

<b>Example:</b> Extract sequence from FASTA file.
<pre><code>&gt; tbed3 = Bed3("chr1\\t50\\t150")
&gt; print tbed3.getSeq("test/test.fa")).upper()
</code></pre>
Output:
<pre>
CAGAAAGCCTTACTGTTGCATTTTGTTAGTTTCTGTTTTCCTCAACAACTAATATGAAGTTCTTTAGCATAACAAGGATCTGCCTTTGTAAAAGAAAAAG
</pre>

<b>Example:</b> Extract information from Wiggle file.
<pre><code>&gt; print "Get the value in base pair resolution:\n", numpy.round(tbed.getWig("test/test.bw"), 2)
&gt; print "Get a list of overlapped Wiggles:\n", tbed.getWigList("test/test.bw")
</code></pre>
Output:
<pre>
Get the value in base pair resolution:
[ 0.41  0.41  0.41  0.41  0.41  0.41  0.41  0.41  0.41  0.41  0.41  0.41
  0.41  0.41  0.41  0.41  0.41  0.41  0.41  0.41  0.41  0.41  0.41  0.41
  0.41  0.41  0.41  0.41  0.41  0.41  0.41  0.41  0.41  0.41  0.41  0.41
  0.41  0.41  0.41  0.41  0.41  0.41  0.41  0.41  0.41  0.41  0.41  0.41
  0.41  0.41  0.33  0.33  0.33  0.33  0.33  0.33  0.33  0.33  0.33  0.33
  0.33  0.33  0.33  0.33  0.33  0.33  0.33  0.33  0.33  0.33  0.33  0.33
  0.33  0.33  0.33  0.33  0.33  0.33  0.33  0.33  0.33  0.33  0.33  0.33
  0.33  0.33  0.33  0.33  0.33  0.33  0.33  0.33  0.33  0.33  0.33  0.33
  0.33  0.33  0.33  0.33]
Get a list of overlapped Wiggles:
[(50, 100, 0.4099999964237213), (100, 150, 0.33000001311302185)]
</pre>

# BedGraph

- **BedGraph**(s) are actually a group of fixed-length chromosome regions (**Bed3**), with a score for each of them.
- **BedGraph** format has 0-based coordinates just like Bed format: [start-1,stop).

Definition of **BedGraph** class:

<pre><code>class BedGraph(Bed3):
    ''' This class is for UCSC BedGraph format.'''
  11 lines:  def __init__(self,x):-------------------------------------------------------------------------------------------------------
   3 lines:  def __str__(self):----------------------------------------------------------------------------------------------------------
</code></pre>

<b>Example:</b> Create a BedGraph object.
<pre><code>&gt; tbedgraph = BedGraph("chr19\\t49302000\\t49302300\\t-1.0")
&gt; print tbedgraph
</code></pre>
Output:
<pre>
chr19 49302000 49302300 -1.0
</pre>

# Wiggle

- **Wiggle**(s) are actually a group of fixed-length chromosome regions (**Bed3**), with a score for each of them.
- **Wiggle** format has 1-based coordinates, [start,stop], which will be converted to 0-based Bed format: [start-1,stop).

Definition of **Wiggle** class:

<pre><code>class Wiggle(Bed3):
    ''' Definition of Wiggle class. '''
  11 lines:     def __init__(self,x):----------------------------------------------------------------------------------------------------
   3 lines:     def __str__(self):-------------------------------------------------------------------------------------------------------
   3 lines:     def span(self):----------------------------------------------------------------------------------------------------------
   3 lines:     def bedstr(self):--------------------------------------------------------------------------------------------------------
</code></pre>

<b>Example:</b> Create <b>Wiggle</b> instances and print it in different coordinate systems.
<pre><code>&gt; twig = Wiggle("chr1\\t51\\t100\\t13.5")
&gt; print twig
&gt; print twig.bedstr()
</code></pre>
Output:
<pre>
chr1  51  100  13.5
chr1  50  100  13.5
</pre>

# Peak
- **Peak** class uses MACS (Zhang, Liu et al. 2008) output as a template.
- **Peak** format has 1-based coordinates, [start,stop], which will be converted to 0-based Bed format: [start-1,stop).

The definition of **Peak** class:

<pre><code>class Peak(Bed3):
    ''' Definition of Peak class. '''
  15 lines:     def __init__(self,x):----------------------------------------------------------------------------------------------------
   3 lines:     def __str__(self):-------------------------------------------------------------------------------------------------------
   3 lines:     def bedstr(self):--------------------------------------------------------------------------------------------------------
</code></pre>

<b>Example:</b> content of test_peaks.xls.
test_peaks.xls
<pre>
&#35; This file is generated by MACS version 1.4.2 20120305
&#35; ARGUMENTS LIST:
&#35; name = mESC_R1_Ago1
&#35; format = AUTO
&#35; ChIP-seq file = mESC_R1_Ago1.bam
&#35; control file = mESC_R1_Input.bam
&#35; effective genome size = 1.87e+09
&#35; band width = 300
&#35; model fold = 10,30
&#35; pvalue cutoff = 1.00e-05
&#35; Large dataset will be scaled towards smaller dataset.
&#35; Range for calculating regional lambda is: 1000 bps and 10000 bps
<br>&#35; tag size is determined as 50 bps
&#35; total tags in treatment: 46061613
&#35; tags after filtering in treatment: 11980673
&#35; maximum duplicate tags at the same position in treatment = 1
&#35; Redundant rate in treatment: 0.74
&#35; total tags in control: 15954746
&#35; tags after filtering in control: 15674106
&#35; maximum duplicate tags at the same position in control = 1
&#35; Redundant rate in control: 0.02
&#35; d = 58
chr     start   end     length  summit  tags    -10*log10(pvalue)       fold_enrichment FDR(%)
chr1    3661094 3661241 148     91      8       51.89   8.20    1.51
chr1    4132101 4132256 156     99      8       59.51   13.46   1.82
chr1    6204356 6204528 173     54      9       64.48   15.74   2.11
chr1    9538009 9538250 242     113     13      53.76   8.19    1.70
chr1    9933748 9933982 235     125     14      60.73   7.95    1.88
chr1    9988600 9988767 168     123     8       56.91   13.46   1.78
</pre>
Read this file using **BioReader** and print in different coordinate systems.
<pre><code>&gt; from ngslib import IO
&gt; for tpeak in IO.BioReader("test/test_peaks.xls",ftype="macs", mask="#", skip = 1) # mask the comment lines and skip the header
     print tpeak
     print tpeak.bedstr()
</code></pre>
Output:
<pre>
1-based: chr1   3661094 3661241 148     91      8       51.89   8.2     1.51
0-based: chr1   3661093 3661241 148     91      8       51.89   8.2
1-based: chr1   4132101 4132256 156     99      8       59.51   13.46   1.82
0-based: chr1   4132100 4132256 156     99      8       59.51   13.46
1-based: chr1   6204356 6204528 173     54      9       64.48   15.74   2.11
0-based: chr1   6204355 6204528 173     54      9       64.48   15.74
1-based: chr1   9538009 9538250 242     113     13      53.76   8.19    1.7
0-based: chr1   9538008 9538250 242     113     13      53.76   8.19
1-based: chr1   9933748 9933982 235     125     14      60.73   7.95    1.88
0-based: chr1   9933747 9933982 235     125     14      60.73   7.95
1-based: chr1   9988600 9988767 168     123     8       56.91   13.46   1.78
0-based: chr1   9988599 9988767 168     123     8       56.91   13.46
</pre>

# Bed

- **Bed** is a 6-fields Bed format. It has three more fields than Bed3: id, score and strand. 
- **Bed** format is more convenient to annotate biological objects, such as noncoding RNA, Repeat elements, promoters and UTRs/Introns/Exons.

Definition of **Bed** class:

<pre><code>class Bed(Bed3):
  32 lines:     def __init__(self,x):----------------------------------------------------------------------------------------------------
   4 lines:     def __str__(self):-------------------------------------------------------------------------------------------------------
   6 lines:     def __add__(self, B):----------------------------------------------------------------------------------------------------
   3 lines:     def __cmp__(self,other):-------------------------------------------------------------------------------------------------
   7 lines:     def rc(self):------------------------------------------------------------------------------------------------------------
   8 lines:     def extend(self,up=0,down=0):--------------------------------------------------------------------------------------------
   4 lines:     def cmpStrand(self,bed):-------------------------------------------------------------------------------------------------
   6 lines:     def getTSS(self):--------------------------------------------------------------------------------------------------------
</code></pre>

1. <b>Example:</b> Extract sequence for a given miRNA, then get the reverse complementary sequence.
<pre><code>&gt; miRNA_6341 = Bed("chr1\\t12416097\\t12416119\\tMIMAT0025084_1;mmu-miR-6341;MI0021869_1\\t0\\t+")
&gt; print ">"+miRNA_6341.id
&gt; print miRNA_6341.getSeq("~/Data/mm9/mm9.fa")
&gt; miRNA_6341.strand = "-"
&gt; print ">"+miRNA_6341.id+"_reverse_complement"
&gt; print miRNA_6341.getSeq("~/Data/mm9/mm9.fa")
</code></pre>
Output:
<pre>
&gt;MIMAT0025084_1;mmu-miR-6341;MI0021869_1
AGTGCAATGATATTGTCACTAT
&gt;MIMAT0025084_1;mmu-miR-6341;MI0021869_1_reverse_complement
ATAGTGACAATATCATTGCACT
</pre>

<b>Example:</b> Extract the promoter sequence (TSS upstream 200bp) of noncoding RNA BC1.
<pre><code>^gt; from ngslib import Bed, Utils
&gt; ncrna = Bed("chr7\\t100808784\\t100808949\\tBC1\\t0\\t-") 
&gt; promoter = ncrna.getTSS().extend(200, -1) # extend 200 upstream and trim the last TSS position
&gt; print promoter
&gt; print ">"+promoter.id
&gt; print Utils.formatSeq(promoter.getSeq("~/Data/mm9/mm9.fa"), 100) # format sequence in 100bp per line
</code></pre>
Output:
<pre>
chr7    100808949       100809149       BC1_TSS_up200_down-1    0.00    -
&gt;BC1_TSS_up200_down-1
AACACATGTAATTTCTCAATTATTGCTCCAGTGCAATGTCTGCCTGCCTGCTGCCATGTGCTTTGTCATGAAAGTCACAGACTCTGACCCTCTGAAATTT
CATGCCCCCAAAGAAACACTTGTTTCTCTAAGTACTCTTTGTCATGTTTTTTGTAACCACAATAAAAAATTAATTATGACAAACATTTATAAATAATTTA
</pre>

# Other Bed extendable format ([UCSC collected format](http://genome.ucsc.edu/FAQ/FAQformat.html#format9))

**Bed3** extendable format:

- Personal Genome SNP format
- VCF (Variant Call Format)

**Bed** extendable format:

- ENCODE RNA elements: BED6 + 3 scores format
- ENCODE narrowPeak: Narrow (or Point-Source) Peaks format
- ENCODE broadPeak: Broad Peaks (or Regions) format
- ENCODE gappedPeak: Gapped Peaks (or Regions) format
- ENCODE tagAlign: BED3+3 format (historical)
- ENCODE pairedTagAlign: BED6+2 format (historical)
- ENCODE peptideMapping: BED6+4 format

<p></p>
<b>Example:</b> for any Bed3+ or Bed6+ format, we can use **BioReader** to parse it into a Bed3/Bed format. Here we take ENCODE **narrowPeak** format as an example. 
NarrowPeak format definition:
<pre>
This format is used to provide called peaks of signal enrichment based on pooled, normalized (interpreted) data. It is a BED6+4 format.
<br>chrom - Name of the chromosome (or contig, scaffold, etc.).
chromStart - The starting position of the feature in the chromosome or scaffold. The first base in a chromosome is numbered 0.
chromEnd - The ending position of the feature in the chromosome or scaffold. 
name - Name given to a region (preferably unique). Use '.' if no name is assigned.
score - Indicates how dark the peak will be displayed in the browser (0-1000). 
strand - +/- to denote strand or orientation (whenever applicable). Use '.' if no orientation is assigned.
signalValue - Measurement of overall (usually, average) enrichment for the region.
pValue - Measurement of statistical significance (-log10). Use -1 if no pValue is assigned.
qValue - Measurement of statistical significance using false discovery rate (-log10). Use -1 if no qValue is assigned.
peak - Point-source called for this peak; 0-based offset from chromStart. Use -1 if no point-source called.
Here is an example of narrowPeak format:
<br>track type=narrowPeak visibility=3 db=hg19 name="nPk" description="ENCODE narrowPeak Example"
browser position chr1:9356000-9365000
chr1    9356548 9356648 .       0       .       182     5.0945  -1  50
chr1    9358722 9358822 .       0       .       91      4.6052  -1  40
chr1    9361082 9361182 .       0       .       182     9.2103  -1  75
</pre>
It's a Bed6+ format, so we can use **Bed** class to parse it.
<pre><code>&gt; from ngslib import BioReader
&gt; for npeak in IO.BioReader("test.narrowpeak",ftype="bed"):
     print npeak.allFiedls()
</code></pre>
Output:
<pre>
chr1    9356548 9356648 .       0       .       182     5.0945  -1  50
chr1    9358722 9358822 .       0       .       91      4.6052  -1  40
chr1    9361082 9361182 .       0       .       182     9.2103  -1  75
</pre>

<b>Example:</b> for **Any** format that has at least chrom, start and stop information in each line can be converted into **Bed3/Bed** format using **BioReader**. Users don't bother to construct a new class for it.
<br>Example file:
<pre>
&#35;bin    name    chrom   strand  txStart txEnd   cdsStart        cdsEnd
0       NM_001195025    chr1    +       134212701       134230065       134212806       134228958
0       NM_028778       chr1    +       134212701       134230065       134212806       134228958
1       NM_008922       chr1    -       33510655        33726603        33510930        33725856
</pre>
We have chrom, start, stop, name and strand information here, so we can make the **ftype** like this: "3;5;6;2;-;4" (3:chrom, 5:start, 6:stop, 2:name, -:not available, 4: strand)
<pre><code>&gt; from ngslib import IO
&gt; for tbed in IO.BioReader(infile, ftype='3;5;6;2;-;4', mask="#"): 
    print tbed.allFields()
</code></pre>
Output:
<pre>
chr1    134212701       134230065       NM_001195025    0.00    +       0       134212806       134228958
chr1    134212701       134230065       NM_028778       0.00    +       0       134212806       134228958
chr1    33510655        33726603        NM_008922       0.00    -       1       33510930        33725856
</pre>
Pretend that we didn't know the strand information, we might make **fytpe** like this: "3:5:6:2"
<pre><code>&gt; for tbed in IO.BioReader("test/test.tab",ftype='3:5:6:2',mask = "#"):
     print tbed.allFields()
</code></pre>
Output:
<pre>
chr1    134212701       134230065       NM_001195025    0.00    .       0       +       134212806       134228958
chr1    134212701       134230065       NM_028778       0.00    .       0       +       134212806       134228958
chr1    33510655        33726603        NM_008922       0.00    .       1       -       33510930        33725856
</pre>


<div class="footer">
    &copy; 2017, Yunfei Wang (yfwang0405ATgmail.com), The University of Texas MD Anderson Cancer Center
</div>