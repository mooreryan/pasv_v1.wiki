Clustal Omega and MAFFT are supported directly. However, any MSA software should work if it is on your path. You just need to set the `-i` option to tell `pasv` how your favorite MSA program handles input and output.

## Example

If Clustal Omega weren't supported already, here is how you could use it with `pasv`.

Running `clustalo --help` shows an example of running Clustal Omega like this...

```
clustalo -i my-in-seqs.fa -o my-out-seqs.fa -v
```

The key here is you specify input and output files to the program. In this case it is `-i input_file -o output_file`. To tell `pasv` how to use this, you would pass in `'\-i %s \-o %s'` to `pasv`'s `-i` option like so

```
$ pasv -a clustalo -i '\-i %s \-o %s' ...           
```

Note the `\` in front of the `-` characters.  This lets PASV know that the `-` is part of the flag you want to pass to the MSA.

## Another example

Let's see how we could use MAFFT if it weren't already available.

MAFFT is a bit different in that it writes output to standard out rather than to a file directly. PASV can handle this too!

First, run `mafft -h` to see how MAFFT handles input and output files. It's pretty simple...

```
mafft in > out
```

Nice...so how do we tell PASV about this? This is how the command would start...

```
$ pasv -a mafft -i '%s > %s' ...
```

## Using a new aligner

The last two examples were just to show you how the I/O format strings work in PASV. Let's try to use Muscle, which PASV does not support out of the box.

First, figure out how `muscle` handles input and output by running `muscle -h`. You will see a bunch of stuff including

```
muscle -in <inputfile> -out <outputfile>
```

Great, so now we build the I/O string like this `'\-in %s \-out %s'` and pass everything in to the `pasv` command like this

```
pasv -a muscle -i '\-in %s \-out %s' ...
```

Note again that `muscle` will have to be available on your path for this to work.
