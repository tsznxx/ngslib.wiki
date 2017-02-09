# Align2Seq

**Align2Seq** is used to merge two sequences together.

Suppose we have two sequences like this:
<pre>
read1: TAATATGAAGTTCTTTAGCATAACAAGGATCTGCCTTTGTAAAAGAAAAAGAAAGAAAGAGCGAAAGAAA
                                      |||||||||||||||||||||||||||||||||||||||
read2:                                TGCCTTTGTAAAAGAAAAAGAAAGAAAGAGCGAAAGAAAGAAAAGAACTGAGGACAGCATTCTTTTCTCT
</pre>
There are other parameters here: mismatch rate < 10%, minimum overlap > 20, the seed length should be floor(20/(20*10%+1))=6 (There must be at least a continuous matched string with length >=6)

Run the program like this:
<pre><code>python Align2Seq.py str1 str2 0.1 6 20</code></pre>

Source code:

<pre><code>#!/usr/bin/python
#Last-modified: 23 Sep 2013 10:50:59 AM

#         Module/Scripts Description
# 
# Copyright (c) 2008 Yunfei Wang <Yunfei.Wang1@utdallas.edu>
# 
# This code is free software; you can redistribute it and/or modify it
# under the terms of the BSD License (see the file COPYING included with
# the distribution).
# 
# @status:  experimental
# @version: 1.0.0
# @author:  Yunfei Wang
# @contact: yfwang0405@gmail.com

# ------------------------------------
# python modules
# ------------------------------------

import os,sys
import string

def matchscore(sstr1,sstr2):
    ''' Calculate the mismatch rate of two strings. '''
    score = sum([ sstr1[i]!=sstr2[i] and 1 or 0 for i in range(len(sstr1))])/float(len(sstr1)) # number of mismatch
    return score

def SeqOverlap(lstr1, lstr2, mmrate = 0.1, seed = 6, overlen=20):
    ''' get the merged sequence of two sequences if they are overlapped. '''
    l1 = len(lstr1)
    l2 = len(lstr2)
    for i in xrange(len(lstr1)-seed+1):
        sstr1 = lstr1[i:(i+seed)]
        j = lstr2.find(sstr1)
        ostr = ''
        if j>=0: # match
            # calculate relative coordinates
            if i>=j:
                start1 = 0
                end1 = l1
                start2 = i-j
                end2 = l2 + start2
                mstart1 = start2
                mstart2 = 0
            else:
                start1 = j-i
                end1 = l1 +start1
                start2 = 0
                end2 = l2
                mstart1 = 0
                mstart2 = start1
            soverlen = min(end1,end2) - max(start1,start2)
            print start1,start2,end1,end2
            if soverlen>overlen: # overlap > treshold
                score = matchscore(lstr1[mstart1:(mstart1+soverlen)],lstr2[mstart2:(mstart2+soverlen)])
                if score < mmrate:
                    # generate overlapped sequence
                    ostr += lstr1[start1:start2] if start1 < start2 else lstr2[start2:start1]
                    ostr += lstr1[mstart1:(mstart1+soverlen)]
                    ostr += lstr1[end2-start1:l1] if end2 < end1 else lstr2[end1-start2:l2]
                    return(soverlen, ostr)
    return None

def test():
    ''' Test SeqOverlap function. '''
    num = 70
    lstr="TAATATGAAGTTCTTTAGCATAACAAGGATCTGCCTTTGTAAAAGAAaaagaaagaaagagcgaaagaaagaaaAGAACTGAGGACAGCATTCTTTTCTCT".upper()
    lstr1=lstr[0:num]
    lstr2=lstr[(len(lstr)-num):]
    print lstr,len(lstr)
    print lstr1
    print lstr2
    print SeqOverlap(lstr1,lstr2)

if __name__=="__main__":
    if len(sys.argv)==1:
        sys.exit("Example:"+sys.argv[0]+" seq1 seq2 mismatchrate(0.1) seedlen(10) minoverlaplen(20) ")
    elif sys.argv[1]=="test":
        test()
        sys.exit()
	print SeqOverlap(sys.argv[1],sys.argv[2],float(sys.argv[3]),int(sys.argv[4]),int(sys.argv[5]))</code></pre>  