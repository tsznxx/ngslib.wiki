# IO 

- **IO** contains multiple Readers and Iterators for various biological data format. The **BioReader** function provides a universal wrapper for all these Readers and Converters. Usually it requires two parameters, infile and format, and yields an object each time.

-  **IO** is an extendable class. User can easily incorporate any other data format by adding a Reader or a Converter function to the **IO** class and then include it in the **converters/readers** in the **BioReader** function.


Structure of BioReaer:

![IO](https://github.com/tsznxx/imgs/blob/master/ngslib/IO.jpg)

# Contents 

- **mopen** and **mclose** are used to open/close files from multiple sources.. 
- **BioReader** is a wrapper of all other Readers and Converters. 
- **Converter** such as BowtieToBed. It requires a string vector as input and returns an object.
- **Reader** such as SeqReader. It requires infile and ftype as input and iteratively returns objects in that file.
- User can add their own Readers and Converters in the **IO** class.

Definition of **IO** class:
<pre>
<code>class IO(object):
    ''' Universal parser for various biological data fomrat. '''
    converters={ None:lambda x:x,'bed3':Bed3,'macs':Peak,'peak':Peak, 'bed':Bed, 'genepred':GeneBed}
    readers = {}
    # querylst = ['bed','bed3','bedgraph','peak','genepred','bam','any']
    # dblst    = ['bed','bed3','bedgraph','peak','genepred','bam','any','bigwig','fasta']
  16 lines:     def mopen(infile,ftype='r'):-------------------------------------------------------------------------------------------------
   5 lines:     def mclose(fh):--------------------------------------------------------------------------------------------------------------
  29 lines:     def anyToBed(strvec,ftype):--------------------------------------------------------------------------------------------------
   5 lines:     def bowtieToBed(strvec):-----------------------------------------------------------------------------------------------------
   5 lines:     def SOAPToBed(x):------------------------------------------------------------------------------------------------------------
   9 lines:     def SAMToBed(x):-------------------------------------------------------------------------------------------------------------
  19 lines:     def SAMToBeds(x):------------------------------------------------------------------------------------------------------------
  42 lines:     def seqReader(infile,ftype='fasta'):-----------------------------------------------------------------------------------------
   9 lines:     def twoBitReader(infile,ftype='2bit'):---------------------------------------------------------------------------------------
  40 lines:     def wigReader(infile,ftype='wig'):-------------------------------------------------------------------------------------------
  63 lines:     def bamReader(infile, ftype = 'bam'):----------------------------------------------------------------------------------------
   6 lines:     def BioConverter(ftype=None):------------------------------------------------------------------------------------------------
  60 lines:     def BioReader(infile,ftype=None,**kwargs):-----------------------------------------------------------------------------------</code>
</pre>


# File operator: mopen and mclose

- **mopen** is used to open files from different sources: stringFile, text file, gzip file, stdin, stdout and stderr.
- **mclose** is used to close files opened by **mopen**. Currently, it is equal to call the close() by file handle.
- **with** statement is supported.

<p></p>

1. **Example:** open gziped files
<pre>
<code>from ngslib import IO
&#35; Always use <font color="red">with</font> statement to automatically close files
with IO.mopen("test.txt.gz") as fh:
   for line in fh:
      print line,</code>
</pre>

2. **Example:** Open file from "stdin" and write into "stdout".
Suppose we have a python script, do_copy.py like this:
<pre>
<code>from ngslib import IO
with IO.mopen("stdin") as ifh:
    with IO.mopen("stdout",'w') as ofh:
        for line in ifh:
            print >> ofh, line.rstrip()</code>
</pre>
In command line, we can do it like this:
<pre>
<code>more test.txt | python do_copy.py >test_copy.txt</code></pre>

3. **Example:** Open file from stringFile and write into "stdout".
<pre>
<code>with IO.mopen(stringFile("A\\nB\\nC")) as ifh:
    with IO.mopen("stdout",'w') as ofh:
        for line in ifh:
            print line.rstrip()</code>
</pre>
Output:
<pre>
A
B
C
</pre>
