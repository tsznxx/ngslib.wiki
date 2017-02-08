# Seq

- **Seq** is used to present biological sequences, such as DNA, RNA and protein sequences.

Structure of **Seq** class and its derivatives (**Fasta** is not a derivative of **Seq** class but contains a **Seq** object as an member variable.)

[[https://github.com/tsznxx/imgs/blob/master/ngslib/Seq.jpg]]


Definition of **Seq** class:

<pre><code>class Seq(str):
    ''' genomic or protein sequences. '''
   3 lines:     def __init__(self,seq = ''):---------------------------------------------------------------------------------------------
  10 lines:     def formatSeq(self, length = 100):---------------------------------------------------------------------------------------
   3 lines:     def length(self):--------------------------------------------------------------------------------------------------------
   3 lines:     def __str__(self):-------------------------------------------------------------------------------------------------------
</code></pre>

1. **Example:** create a sequence and print it in fixed length (50bp)
<pre><code>&gt; from ngslib import Seq
&gt; tseq = Seq("ACACACAGTACGTACGTAGCTGCTATCGTACGAGCACATCTACGTAGTCGACGCGTACGCGAGCGACGACGAGCTACTCGTACGTACGACGCATCGCA")
print "Sequences length is {0}".format(tseq.length())
&gt; print tseq.formatSeq(50)
</code></pre>
Output:
<pre>
Sequences length is 98
ACACACAGTACGTACGTAGCTGCTATCGTACGAGCACATCTACGTAGTCG
ACGCGTACGCGAGCGACGACGAGCTACTCGTACGTACGACGCATCGCA
</pre>

# DNA

- **DNA** class.

Definition of **DNA** class:

<pre><code>class DNA(Seq):
    ''' DNA sequences. '''
   3 lines:     def __init__(self, seq = ''):--------------------------------------------------------------------------------------------
   3 lines:     def rc(self):------------------------------------------------------------------------------------------------------------
   4 lines:     def GCContent(self):-----------------------------------------------------------------------------------------------------
   4 lines:     def MW(self):------------------------------------------------------------------------------------------------------------
</code></pre>

1. **Example:** create a DNA sequence, and calculate the GC content and molecular weight.
<pre><code>&gt; tdna = DNA(tseq)
&gt; print "GC content is {0}".format(tdna.GCContent())
&gt; print "Molecular weight is {0}".format(tdna.MW())
</code></pre>
Output:
<pre>
GC content is 0.5612
Molecular weight is 30220.81
</pre>

# RNA

- **RNA** class

Definition of **RNA** class:

<pre><code>class RNA(Seq):
    ''' RNA sequences. '''
   3 lines:     def __init__(self, seq = ''):--------------------------------------------------------------------------------------------
   3 lines:     def rc(self):------------------------------------------------------------------------------------------------------------
   4 lines:     def GCContent(self):-----------------------------------------------------------------------------------------------------
 </code></pre>

1. **Example:** create a RNA sequence and calculate the GC content.
<pre><code>&gt; trna = RNA(tseq)
&gt; print trna
&gt; print "GC content is {0}".format(trna.GCContent())
</code></pre>
Output:
<pre>
ACACACAGUACGUACGUAGCUGCUAUCGUACGAGCACAUCUACGUAGUCGACGCGUACGCGAGCGACGACGAGCUACUCGUACGUACGACGCAUCGCA
GC content is 0.5612
</pre>

# Fasta

- **[Fasta][1]** is commonly used for sequence presentation. It has only two elements, sequence name and sequence.


[1]: http://www.ncbi.nlm.nih.gov/BLAST/blastcgihelp.shtml

 

Definition of **Fasta** class:

<pre><code>class Fasta:
    '''Fasta format.'''
   6 lines:     def __init__(self,name='',seq='',description=None):----------------------------------------------------------------------
   3 lines:     def length(self):--------------------------------------------------------------------------------------------------------
   5 lines:     def __str__(self):-------------------------------------------------------------------------------------------------------
</code></pre>

1. **Example:** create a DNA sequence, get its reverse complementary sequence and print it in fixed length (50bp).
<pre><code>&gt; from ngslib import DNA, Fasta
&gt; tfasta = Fasta("testseq", DNA("ACACACAGTACGTACGTAGCTGCTATCGTACGAGCACATCTACGTAGTCGACGCGTACGCGAGCGACGACGAGCTACTCGTACGTACGACGCATCGCA"))
&gt; print tfasta
&gt; tfasta.seq = tfasta.seq.rc().formatSeq(50)
&gt; print tseq
</code></pre>
Output:
<pre>
&gt;testseq
TGCGATGCGTCGTACGTACGAGTAGCTCGTCGTCGCTCGCGTACGCGTCG
ACTACGTAGATGTGCTCGTACGATAGCAGCTACGTACGTACTGTGTGT
&gt;testseq
TGCGATGCGTCGTACGTACGAGTAGCTCGTCGTCGCTCGCGTACGCGTCG
ACTACGTAGATGTGCTCGTACGATAGCAGCTACGTACGTACTGTGTGT
</pre>

# Fastq 

- **[Fastq][2]** format is frequently used in high-throughput sequencing.

[2]: http://en.wikipedia.org/wiki/FASTQ_format

Definition of **Fastq** class:

<pre><code>class Fastq(Fasta):
    ''' Fastq format. '''
   4 lines:     def __init__(self, name, seq, qual = '', description = ''):--------------------------------------------------------------
   3 lines:     def __str__(self):-------------------------------------------------------------------------------------------------------
</code></pre>

1. **Example:** create a Fastq sequence and print it.
<pre><code>&gt; tfastq = Fastq("HWI-ST1113_0169:4:1101:4037:2446#CGATGT/1", "CTATAGGAGTGCAACAATACCCGATGAGCTGTGGAG", qual="abbeeeeegggggihiiiiihiihiihhiihfhiii")
&gt; print tfastq
&gt; print "Fastq->Fasta:"
&gt; print Fasta.\_\_str\_\_(tfastq)
</code></pre>
Output:
<pre>
@HWI-ST1113_0169:4:1101:4037:2446#CGATGT/1
CTATAGGAGTGCAACAATACCCGATGAGCTGTGGAG
+
abbeeeeegggggihiiiiihiihiihhiihfhiii
Fastq->Fasta:
&gt;HWI-ST1113_0169:4:1101:4037:2446#CGATGT/1
CTATAGGAGTGCAACAATACCCGATGAGCTGTGGAG
</pre>

2. **Example:** Convert Fasta format to Fastq format.
<pre><code>&gt; ta=Fasta("HWI-ST1113_0169:4:1101:4642:2262#CGATGT/1","CATTTTTTTCTGTAATTTTAGGGTTTATTTTTGGGG")
&gt; tq = Fastq(ta.id,ta.seq)
&gt; print tq
</code></pre>
Output:
<pre>
@HWI-ST1113_0169:4:1101:4642:2262#CGATGT/1
CATTTTTTTCTGTAATTTTAGGGTTTATTTTTGGGG
+
IIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIII
</pre>