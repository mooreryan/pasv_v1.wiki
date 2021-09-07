You can pass in command line arguments to whichever MSA software you want to use with the `-p` (long form: `--alignment-parameters`) flag. Say you want to do more iterations in Clustal Omega. If you look at the Clustal Omega help page, the option for this is `--iter num_of_iterations`. So, to instruct Clustal Omega program to use 3 iterations in the PASV pipeline, you would need to pass the following into the `pasv` CLI.

```
$ pasv -p '\--iter 3' ...
```

**NOTE**: Please note the `\` in front of the first `-` in the command being passed.  This is required to properly parse the options.

How about if we want to use MAFFT and adjust the gap opening penalty to 3. The option for gap opening penalty in MAFFT is `--op`. Just so you can see how it's done, let's also change the `--maxiterate` option at the same time. So in PASV, you would do that like so

```
$ pasv -a mafft -p '\--op 3 \--maxiterate 1000' ...
```

## Threads in the MSA software

By default, PASV tells `mafft` and `clustalo` to use a single thread/CPU.  This is because PASV will spawn as many instances of the alignment software as specified by the `--threads` option.