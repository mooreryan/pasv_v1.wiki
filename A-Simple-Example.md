You can run PASV on the test files by running `make test` or by using a command like this:

```
$ pasv \
    --aligner mafft \
    --min-count 1 \
    --threads 4 \
    --start 200 \
    --end 800 \
    --refs test_files/amk_ref.faa \
    --queries test_files/amk_queries.faa \
    --outdir pasv_test_output \
    500 501
```

## Output

PASV will group the query sequences based on the residues they have at position 500 and 501 with respect to the first reference sequence, and whether the sequences span the region from 200 to 800 w.r.t. the first reference.  Each "group" will get its own output file...something like this:

```
$ tree pasv_test_output/
pasv_test_output/
├── pasv.partition_CF_Yes.fa
├── pasv.partition_ED_No.fa
├── pasv.partition_ED_Yes.fa
├── pasv_counts.txt
└── pasv_types.txt
```

- The fasta files will contain the sequences.  If you don't need that, you can crank up the `--min-count` to something really high (like 99999 or something like that).
- `pasv_counts.txt` lists each "signature" and the number of query sequences with that signature.
- `pasv_types.txt` lists each sequence ID and its signature.
  - It also has some extra info about the alignment itself
  - The extra stuff is meant to help you spot potential problems, but it is still in pre-alpha so feel free to ignore it :)