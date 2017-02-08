# BedList

**BedList** is a list of Beds. It succeeds from **list** class, so it has any function **list** has.

Definition of BedList:

<pre><code>class BedList(list):
    '''List class for hold line objects.'''
   8 lines:     def __init__(self,data=[],description=None):-----------------------------------------------------------------------------
   4 lines:     def readfile(self,infile):-----------------------------------------------------------------------------------------------
   4 lines:     def sort(self):----------------------------------------------------------------------------------------------------------
  11 lines:     def bisect(self,item):---------------------------------------------------------------------------------------------------
   4 lines:     def insort(self, item):--------------------------------------------------------------------------------------------------
  10 lines:     def findOverlap(self, item):---------------------------------------------------------------------------------------------
   9 lines:     def nearestBed(self, item):---------------------------------------------------------------------------------------------- 
   4 lines:     def clear(self):---------------------------------------------------------------------------------------------------------
  38 lines:     def mergeSort(bedfiles): #generator--------------------------------------------------------------------------------------
  23 lines:     def mergeBeds(bedfiles,forcestrand=False): #generator--------------------------------------------------------------------
</code></pre>

<b>Example 1:</b> Create a **BedList** and sort it

<pre><code>from ngslib import Bed3, BedList
tbedlst = BedList()
tbedlst.readfile("test/test.bed",'bed3')
tbedlst.reverse()  #BedList has all the function that **list** has, such as reverse()
for tbed in tbedlst:
    print tbed
</code></pre>
Output:
<pre>
chr1	29478397	29478418
chr1	23298593	23298614
chr1	23298553	23298575
chr1	23279154	23279175
chr1	23279113	23279134
chr1	20672915	20672936
chr1	20672878	20672899
chr1	20669136	20669157
chr1	20669098	20669120
chr1	12416097	12416119
</pre>
Sort the **BedList**. Remember that we have defined **\_\_cmp\_\_** function for **Bed3**, so that the **Bed3** instances can be compared.

<pre><code>tbedlst.sort() # BedList has all the function that **list** has, such as sort()
print tbedlst[0],tbedlst[1]
</code></pre>
Output:
<pre>
chr1	12416097	12416119
chr1	20669098	20669120
chr1	20669136	20669157
chr1	20672878	20672899
chr1	20672915	20672936
chr1	23279113	23279134
chr1	23279154	23279175
chr1	23298553	23298575
chr1	23298593	23298614
chr1	29478397	29478418
</pre>

**Example 2:** Put Beds into BedList in order, then find the overlapped ones for a new Bed.

<pre><code>t1 = Bed3('chr1\t100\t200')
t2 = Bed3('chr1\t120\t220')
t3 = Bed3('chr1\t130\t230')
tlst = BedList()
tlst.insort(t3)
tlst.insort(t2)
tlst.insort(t1)
print 'Beds in tlst:'
for tbed in tlst:
    print tbed
t4 = Bed3('chr1\t210\t250')
print "t4:"
print tbed
# find overlap
print "overlap with tlst:"
for tbed,overlen in tlst.findOverlap(t4):
    print tbed, overlen
</code></pre>
Output:
<pre>
Beds in tlst:
chr1    100     200
chr1    120     220
chr1    130     230
t4:
chr1    210     250
overlap with tlst:
chr1    130     230 20
</pre>

**Example 3:** Merge multiple Bed files. Each Bed files should be sorted before merge. The merged BedList will be sorted as well.

<pre><code># Create two Bed files 
fh1 = open("test1.bed",'w')
fh2 = open("test2.bed",'w')
for i,tbed in enumerate(tbedlst):
    if i%2==0:
        print >>fh1, tbed.extend(500,500)   # odd lines are stored in test1.bed
    else:
        print >>fh2, tbed.extend(500,500)   # even lines are stored in test2.bed
fh1.close()
fh2.close()
</code></pre>
test1.bed
<pre>
chr1    12415597        12416619
chr1    20668636        20669657
chr1    20672415        20673436
chr1    23278654        23279675
chr1    23298093        23299114
</pre>
test2.bed
<pre>
chr1    20668598        20669620
chr1    20672378        20673399
chr1    23278613        23279634
chr1    23298053        23299075
chr1    29477897        29478918
</pre>
Now use mergeSort() to merge these two files. Note: mergeSort() returns an iterator instead of a list.
<pre><code>mbeds = BedList.mergeSort(["test1.bed","test2.bed"], ftype='bed3')
for tbed in mbeds:
    print tbed
</code></pre>
Output: Instead of read the whole files into memory, it only fetches Beds from files when needed.
<pre>
chr1	12415597	12416619
chr1	20668598	20669620
chr1	20668636	20669657
chr1	20672378	20673399
chr1	20672415	20673436
chr1	23278613	23279634
chr1	23278654	23279675
chr1	23298053	23299075
chr1	23298093	23299114
chr1	29477897	29478918
Make sure each file input is sorted!
test1.bed is finished...
test2.bed is finished...
</pre>

**Example 4:** merge overlaped Beds.

<pre><code>for tbed in BedList.mergeBeds(["test1.bed","test2.bed"], ftype='bed3'):
    print tbed
</code></pre>
Output:
<pre>
chr1	12415597	12416619
chr1	20668598	20669657
chr1	20672378	20673436
chr1	23278613	23279675
chr1	23298053	23299114
chr1	29477897	29478918
Make sure each file input is sorted!
test1.bed is finished...
test2.bed is finished...
</pre>