date: 2014-07-22 17:03:59
name: ngslib
---
# NOTE

NGSLib is currently immigrating from wLib. "import wLib" will be replaced by "import ngslib". 

# NGSLib

- **ngslib** is a Python based package aims in Next-Generation Sequencing Analysis.
- **ngslib** is used for manipulating genome annotation and sequence files, such as Fasta, Bed, GenePred, BAM, Wiggle and BigWig formats.
- **ngslib** uses the "lib" and "inc" directories from [Jim Kent's toolkit](http://hgdownload.cse.ucsc.edu/admin/jksrc.zip), and users should read the README file inside and behave accordingly.
- All files are copyrighted, but license is hereby granted for personal, academic and non-profit use. Commercial users should contact [Yunfei Wang](mailto:yfwang0405@gmail.com) in details.

#Prerequisites:

**Python packages: (will be installed automatically while installing ngslib)**

1. [numpy](http://www.numpy.org/)package for scientific computing with Python
2. [pysam](http://code.google.com/p/pysam/) for SAM/BAM file manipulation
3. [argparse](http://docs.python.org/2.6/library/argparse.html)Parser for command-line options. (Python 2.6 only)

**Other requirements in some rare cases: (need to be installed separately)**

1. python-dev for the Python.h include file. (Ubuntu only, sudo apt-get install python-dev)
2. libpng for compile Kentlib. (Ubuntu only, sudo apt-get install libpng-dev)

# Installation from PYPI
<pre><code>&gt; easy_install --prefix=<font color=red>install_path</font> ngslib</code></pre>

# Installation from source code


This package is based on Python 2.6 or 2.7. This package has been tested on CentOS 6.4, Fedora 17, RedHat 5.5 and Ubuntu 12.04. Other platforms might not work well.

**Download source file:**
<pre><code>&gt; easy_install --editable  --build-directory <font color=red>download_path</font> ngslib</code></pre>

**General installation instructions:**

1. Set [PYTHONPATH](pythonpath) environment variable.

2. Specify the install path by "--prefix=<font color=red>install_path</font>". In general, set "--prefix=$HOME/local"
<pre><code>&gt; cd ngslib
&gt; python setup.py build
&gt; python setup.py install --prefix=<font color=red>install_path</font>
</code></pre>

# Contents

**Data Structure**

- Seq(Seq): sequence format.
- Fasta(Fasta): Fasta format. 
- [Bed](Bed): Genome interval format.  
- [GeneBed](Bed): Gene annotation format.
- [BedList](BedList): List of Bed and its derived formats.
- [BedMap](BedMap): Arrange Bed or GeneBed using Bin index technology for fast overlapping search.

**Modules**

- [BioReader](IO): A general parser for Bed, Wiggle, Peak, GeneBed and other formats. 
- [StringFile](StringFile): read string as a file.
- [DB](DB): Build index for fast accessing for biological files.
- [BigWigFile](BigWigFile): Fast access of BigWig file.
- [FastaFile](FastaFile): Fast retrieve sequence from huge genome in Fasta format.
- [TwoBitFile](TwoBitFile): Fast retrieve sequence from huge genome in TwoBit format.
- [wRNA](wRNA): RNA structure prediction and visualization.
- [Pipeline](Pipeline): Build pipeline using python wrapped shell commands and tools.
- [Utils](Utils): Utilities

**Scripts**

- wBedToFasta.py
- wBedExtend.py
- wBamToWig.py

# Main features

- Fast.
- Uniform coding style and Universal interface. 
- Simplified.
- Clarified.

# Citation

- Please cite [http://ngslib.appspot.com](http://ngslib.appspot.com).

<div class="footer">
    &copy; 2013, Yunfei Wang (yfwang0405ATgmail.com), The University of Texas at Dallas
</div>