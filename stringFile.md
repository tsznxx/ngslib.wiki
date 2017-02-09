# stringFile

**stringFile** is used to wrap a *string* as a *file* ojbect.

# Write to stringFile

<pre>
<code>from ngslib import stringFile
mstr = ''
with stringFile() as ofh:
    print >>ofh, "First line.\nSecond line."
    mstr = ofh.getvalue() # save stringFile content to a sting object.
print mstr</code>
</pre>

Output:
<pre>
First line.
Second line.
</pre>

# Read from stringFile
<pre>
<code>with stringFile(mstr) as ifh:
    for line in ifh:
        print line.rstrip()</code>
</pre>
Output:
<pre>
First line.
Second line.
</pre>

# **stringFile** is acceptable as **IO.BioReader** input
<pre>
<code>from ngslib import IO,stringFile
mstr=">act-1\\nACGATCGTGCATTACGTCGATCGTAGCATGCTAGCTGCGTACGTAGCTTGCTA\\n>egl-1\\nCAGTCTAGCATCGTACGATCGTGCTACGTACGTATCGTACGATCGTACGTAGCT"
for fa in IO.BioReader(stringFile(mstr),'fasta'):
    print fa</code>
</pre>

Output:
<pre>&gt;act-1
ACGATCGTGCATTACGTCGATCGTAGCATGCTAGCTGCGTACGTAGCTTGCTA
&gt;egl-1
CAGTCTAGCATCGTACGATCGTGCTACGTACGTATCGTACGATCGTACGTAGCT</pre>