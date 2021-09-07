You will need to ensure you have a working Ruby interpreter and all of the dependencies satisfied before running PASV.

## Dependencies

### Alignment software

You need to have some kind of multiple sequence alignment (MSA) software installed somewhere on your path. PASV supports [Clustal Omega](http://www.clustal.org/omega/) and [MAAFT](https://mafft.cbrc.jp/alignment/software/) out of the box, but any MSA software will work as long as it is on your [path](https://en.wikipedia.org/wiki/PATH_(variable)).

### Ruby stuff

You need a [Ruby interpreter](https://www.ruby-lang.org/en/downloads/), at least version 2.  There are [lots of ways](https://www.ruby-lang.org/en/documentation/installation/) to install Ruby, but I generally use [rvm](https://rvm.io) to manage it.

In addition to [Bundler](https://bundler.io/), the [Gemfile](https://github.com/mooreryan/pasv/blob/master/Gemfile) has a list of all required Gems.  You will see how to install them below.

## Get the code

Use git to clone the git repository.

```
$ git clone https://github.com/mooreryan/pasv.git
```

or download a release from [here](https://github.com/mooreryan/pasv/releases).

## Get the needed RubyGems

First make sure you have bundler installed.  (Note: As of now, it needs to be `v1.17.3` to match the `Gemfile.lock`.)

```
$ gem install bundler:1.17.3
```

Then, `cd` into the `pasv` directory and type `bundle install`, to install the dependencies.

## Put PASV on your PATH

If you want, you could move or symlink the `pasv` program to somewhere on your path.  Assuming `~/bin` is on your path and that you're in the PASV source directory, you could type

```
$ ln -s $PWD/pasv $HOME/bin
```

to create a symbolic link to the PASV executable.

## Test it out

If you have [GNU Make](https://www.gnu.org/software/make/) installed, you can test out the installation by running the following command from the root of the source directory:

```
$ make test
```
