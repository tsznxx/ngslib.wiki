# **mFile**

**mFile** is an extended **file** class. It is used to open file from various sources, such as **stdin**, **stdout**, **stderr**,  **stringFile** object and gzipped files.
<pre>
<code>from ngslib import mFile</code>
</pre>

# Read from **stdin**

<pre>
<code>from ngslib import mFile
with mFile('stdin') as ifh:
    for line in ifh:
        print line.rstrip()</code>
</pre>

Save this code as testmFile.py, then run:
<pre>
<code>echo "This is an example input." | python testmFile.py</code>
</pre>

Output:
<pre>This is an example input.</pre>

# Write into **stdout** or **stderr**
<pre>
<code>from ngslib import mFile
with mFile('stdout') as ofh:
    print >> ofh, "This is test output."
with mFile('stderr') as ofh:
    print >> ofh, "This is test error output." </code>
</pre>

Save this file into testmFileOutput.py, then run:
<pre>
<code>python testmFileOutput.py  >output.txt 2> erroroutput.txt </code>
</pre>

Content of output.txt:
<pre>This is test output.</pre>

Content of erroroutput.txt:
<pre>This is test error output.</pre>

# Manipulating **gzipped** file
<pre><code>with mFile("test.txt.gz") as ifh:
    for line in ifh:
        print line.rstrip()
with mFile('test2.txt.gz','w') as ofh:
    print >> ofh, "This is a test gzipped output."</code>
</pre>

Note: gzipped input from **stdin** or output to **stdout/stderr** are currently not supported. Use alternative methods like this:

Gzipped input from **stdin**:
<pre>
<code> gunzip -c test.txt.gz | python testgzip.py</code>
</pre>

Gzipped output into **stdout**:
<pre>
<code> python testgzip.py |gzip >test2.txt.gz</code>
</pre>

# Manipulating **stringFile** object
<pre>
<code>from ngslib import mFile,stringFile
mstr='''>act-1
ACGATCGTGCATTACGTCGATCGTAGCATGCTAGCTGCGTACGTAGCTTGCTA
>egl-1
CAGTCTAGCATCGTACGATCGTGCTACGTACGTATCGTACGATCGTACGTAGCT'''
with mFile(stringFile(mstr)) as ifh:
    with mFile(stringFile()) as ofh:
        for line in ifh:
            print >>ofh, line.rstrip()
        # get the string out from stringFile
        print str(ofh).rstrip()</code>
</pre>

Output:
<pre>&gt;act-1
ACGATCGTGCATTACGTCGATCGTAGCATGCTAGCTGCGTACGTAGCTTGCTA
&gt;egl-1
CAGTCTAGCATCGTACGATCGTGCTACGTACGTATCGTACGATCGTACGTAGCT
</pre>