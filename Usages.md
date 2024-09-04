# Options

```
usage: set_caesar.py -c -q [ options ]

options:
  -h, --help          show this help message and exit
  -o , --outdir       Output directory [default: './']
  -s , --start        Selects the inital step: 'blastp', 'hmmsearch', 'filter', 'clustering' or 'selection' [default: 'blastp']
  -t , --threads      Number of CPU threads for diamond and hmmsearch processes [default: 4]
  -m , --mem          Memory limit for diamond process [default: '4G']

Mandatory inputs:
  -c , --config       Configuration file
  -q , --query        Set of reference sequences or hmm file if --start 'hmmsearch'

Search options:
  --id is used only if --start is 'blastp', --hmm-score is used only if --start is 'hmmsearch'

  --id                Retains only candidates above the specified percentage of sequence identity [default: 30.0]
  --cov               Retains only candidates above the specified percentage of query cover [default: 80.0]
  --min-len           Retains only candidates above the specified sequence length [default: 200]
  --max-len           Retains only candidates below the specified sequence length [default: 1000]
  --tax               Superkingdom filter, A: Archaea, B: Bacteria and E: Eukaryota [default: 'ABE']
  --hmm-score         Treshold of the the full sequence score [default: 0.0]

Clustering options:
  --cluster-id        Identity cutoff for the clustering [default: 80.0]
  --cluster-cov       Minimum coverage of cluster member sequence [default: 80.0]

Candidates selection options:
  --gc                Target GC percentage to decide between candidates [default: 50.0]
  -n , --nb-cand      maximum number of candidate per cluster [default: 1]
  --cov-per-cluster   Uses a percentage of each cluster as maximum number of candidates rather than a given number

Phylogeny options:
  -p , --phylo        1: generate a msa and a phylogenetic tree, 0: does not perform the step [default: 1]
  -r , --reduce       1: Builds the tree using only the representative sequences of each cluster, 0: uses all the sequences [default: 1]

Required if --start equals to 'filter', 'clustering' or 'selection':
  if starts is 'filter', could be a directory containing data from blastp/hmmsearch, or directly an output file from blastp/hmmsearch
  if starts is 'clustering' or 'selection', the given must be a filtered data file from the filter step (or with the same format)

  -d , --data         Directory containing data or a data file for the corresponding step

Required if --start equals to 'clustering' or 'selection':
  -f , --fasta-cand   Multi fasta of protein sequences
  --sources           Sources file indicating the sources database of each sequences

Required if --start equals to 'selection':
  --clusters          clusters tsv file

Exclude some protein ids:
  Can be used to re-run pipeline and try to get other candidates

  -u , --update       File containing the list of proteins ids not to be selected as candidates
```

# Usages

Quick usage with default parameters (this start the pipeline with a blastp rather than hmmsearch=:

```
python /CAESAR/set_caesar.py -q references_sequences.fasta -c config.yml
```

## start with Blastp or Hmmsearch

Blastp:

```
python /CAESAR/set_caesar.py -q references_sequences.fasta -c config.yml
```

Hmmsearch:

```
python /CAESAR/set_caesar.py -q reference_pattern.hmm -c config.yml --start hmmsearch
```

## Filter

### modifies the filtering options for blastp and hmmsearch outputs

#### Blastp

```
python /CAESAR/set_caesar.py -q reference_pattern.hmm -c config.yml --id 30 --cov 80 --min-len 200 --max-len 1000 --tax ABE
```

The `--tax` options is used to set the list of superkingdom to keep during the filtering step. Each letter correspond to a superkingdom (A: Archaea, B: Bacteria, E:Eukaryota).

#### hmmsearch

```
python /CAESAR/set_caesar.py -q reference_pattern.hmm -c config.yml --cov 80 --min-len 200 --max-len 1000 --tax ABE
```

By default the `--hmm-score` option is set to 0.0 so to filter results in the .domtblout from hmmsearch, only the size of the sequence and the hmm coverage (calculates for the entire sequence) are used. If another value is given at `--hmm-score` the full sequence score is also used to filter the results.

Exemple for a treshold of 120 for the full sequence score:

```
python /CAESAR/set_caesar.py -q reference_pattern.hmm -c config.yml --hmm-score 120 --cov 80 --min-len 200 --max-len 1000 --tax ABE
```

### start at the Filter step

`-q` can be either a set of sequences or a hmm profile.

```
python /CAESAR/set_caesar.py -q references_sequences.fasta -c config.yml -d unfiltered_data --start filter
```

`unfiletered_data` could be a directory containing the blastp or hmmsearch outputs. Or directly a blastp or hmmsearch output.

## Clustering

### modifies the clustering options

```
python /CAESAR/set_caesar.py -q reference_pattern.hmm -c config.yml --cluster-id 80 --cluster-cov 80
```

### start at the clustering step

```
python /CAESAR/set_caesar.py -q reference_pattern.hmm -c config.yml --cluster-id 80 --cluster-cov 80 -d filtered_data.tsv -f filtered_sequences.fasta --sources sources.txt --start clustering
```

## Candidates Selection

### modifies the candidates selection options

```
python /CAESAR/set_caesar.py -q reference_pattern.hmm -c config.yml --gc 50 -n 1
```

### start at clustering step

```
python /CAESAR/set_caesar.py -q reference_pattern.hmm -c config.yml -d filtered_data.tsv -f filtered_sequences.fasta --sources sources.txt --clusters clusters.tsv --start selection
```

## Phylogeny options

### don't perform the step

```
python /CAESAR/set_caesar.py -q reference_pattern.hmm -c config.yml -p 0
```

### use all the filtered sequences

```
python /CAESAR/set_caesar.py -q reference_pattern.hmm -c config.yml -p 1 -r 0
```

### use only the representative sequence of each clusters

```
python /CAESAR/set_caesar.py -q reference_pattern.hmm -c config.yml -p 1 -r 1
```

NB: `-p 1` and `-r 1` are the default parameters value.

## update option