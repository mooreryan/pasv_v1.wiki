  Overview
  --------

  Use PASV to validate your sequences based on conserved residues in
  an alignment.

  For full documentation, please see the PASV wiki!
  (https://github.com/mooreryan/pasv/wiki).

  Quick Start
  -----------

  Here is a quick example of how you might run PASV:

```
  $ pasv --refs ~/path/to/refs.faa \
      --queries ~/path/to/queries.faa \
      437 439 441 462
```

Note that those positions are numbered with respect to the (unaligned) first sequence in the reference set.  

Examples
--------

- See [this page](https://github.com/mooreryan/pasv/wiki/A-Simple-Example) for a simple example.
- See [this page](./AOX-PTOX-Example) for a more in depth example.  It is the AOX/PTOX example from the manuscript.


Passing args to the MSA software
--------------------------------

See [Passing Arguments to the MSA Software](https://github.com/mooreryan/pasv/wiki/Passing-Arguments-to-the-MSA-Software).

Using other MSA software with PASV
----------------------------------

See [this wiki page](https://github.com/mooreryan/pasv/wiki/Using-Other-MSA-Software).

Usage Notes
-----------

```  
  pasv [-a aligner] [-p 'alignment params'] [-i 'I/O format string'] \
    [-s region_start] [-e region_end] [-o outdir] [-t num cpus] \
    [-m min count] \
    <-r ref_seqs> <-q query_seqs> \
    <pos1 [pos2 ...]>
```

  If you are not interested in a spanning region (aka region of
  interest), do not pass -s and -e or pass: `-s -1 -e -1`.

  When you specify options for the aligner or I/O string for the
  aligner and those options start with a '-' (dash) character, you
  must put a '\\' (backslash) character in front of the dash like
  this:

    -p '\\--threads 1 \\--iterations 1'

  or like this

    -i '\\-i %s \\-o %s'

  Also be sure to use single quotes for these types of arguments.

  If some sequences have identical headers, only the first one will be
  kept.
