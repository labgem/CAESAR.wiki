# Complete Workflow

## Starts with a Blastp step

### Quick Usage

```
python ./CAESAR/set_caesar.py blastp -q references_sequences.fasta -c config.yml
```

### Options

```
usage: set_caesar.py blastp [-h] [-o] [-t] [-m] -c  -q  [--id] [--cov] [--min-len] [--max-len] [--tax] [--cluster-id] [--cluster-cov] [-n  | --cov-per-cluster ] [--gc] [-p] [-r] [-u]

options:
  -h, --help          show this help message and exit
  -o , --outdir       output directory [default: ./]
  -t , --threads      number of cpu threads [default: 6]
  -m , --mem          memory limit for the clustering step [default: 4G]

Mandatory inputs:
  -c , --config       the yaml config file
  -q , --query        set of reference sequences

Blastp options:
  --id                retains only sequences above the specified percentage of sequence identity [default: 30.0]
  --cov               retains only sequences above the specified percentage of query cover [default: 80.0]
  --min-len           retains only sequences above the specified sequence length [default: 200]
  --max-len           retains only sequences below the specified sequence length [default: 200]
  --tax               Superkingdom filter, A: Archaea, B: Bacteria and E: Eukaryota [default: 'ABE']

Clustering options:
  --cluster-id        identity cutoff for the clustering [default: 80.0]
  --cluster-cov       minimum coverage of cluster member sequence

Candidates selection options:
  -n , --nb-cand      maximum number of candidate per cluster [default: 1]
  --cov-per-cluster   uses a percentage of each cluster as maximum number of candidates rather than a given number
  --gc                target GC percentage to decide between candidates [default: 50.0]

Phylogeny options:
  -p , --phylo        1: generate a msa and a phylogenetic tree, 0: does not perform the step [default: 1]
  -r , --reduce       1: builds the tree using only the reprensentative sequences of each cluster, 0: uses all the filtered sequences [default: 1]

Exclude some protein ids:
  Can be used to re-run pipeline and try to get other candidates

  -u , --update       File containing the list of proteins ids not to be selected as candidates
```

### Example of modifying blastp options:

```
python ./CAESAR/set_caesar.py blastp -q references_sequences.fasta -c config.yml --id 55 --cov 90 --min-len 150 --max-len 400 --tax AB
```

## Starts with a Hmmsearch step

### Quick Usage

```
python ./CAESAR/set_caesar.py hmmsearch -q reference_profile.hmm -c config.yml
```

### Options

```
usage: set_caesar.py hmmsearch [-h] [-o] [-t] -c  -q  [--score] [--cov] [--min-len] [--max-len] [--tax] [--cluster-id] [--cluster-cov] [-n  | --cov-per-cluster ] [--gc] [-p] [-r] [-u]

options:
  -h, --help          show this help message and exit
  -o , --outdir       output directory [default: ./]
  -t , --threads      number of cpu threads [default: 6]

Mandatory inputs:
  -c , --config       the yaml config file
  -q , --query        hmm file

Hmmsearch options:
  --score             retains only sequences above the specified full sequence score [default: 0.0]
  --cov               retains only sequences above the specified percentage of hmm profile cover [default: 80.0]
  --min-len           retains only sequences above the specified sequence length [default: 200]
  --max-len           retains only sequences below the specified sequence length [default: 200]
  --tax               Superkingdom filter, A: Archaea, B: Bacteria and E: Eukaryota [default: 'ABE']

Clustering options:
  --cluster-id        identity cutoff for the clustering [default: 80.0]
  --cluster-cov       minimum coverage of cluster member sequence

Candidates selection options:
  -n , --nb-cand      maximum number of candidate per cluster [default: 1]
  --cov-per-cluster   uses a percentage of each cluster as maximum number of candidates rather than a given number
  --gc                target GC percentage to decide between candidates [default: 50.0]

Phylogeny options:
  -p , --phylo        1: generate a msa and a phylogenetic tree, 0: does not perform the step [default: 1]
  -r , --reduce       1: builds the tree using only the reprensentative sequences of each cluster, 0: uses all the filtered sequences [default: 1]

Exclude some protein ids:
  Can be used to re-run pipeline and try to get other candidates

  -u , --update       File containing the list of proteins ids not to be selected as candidates
```

## Example of modifying hmmsearch options:

```
python ./CAESAR/set_caesar.py hmmsearch -q reference_profile.hmm -c config.yml --score 125 --cov 90 --min-len 150 --max-len 400 --tax AB
```

# Starts at the Filter step

**It is not possible to give as input a directory containing both blastp output and .domtblout files without generating an error.**

The blastp output must be formatted as with the diamond software with the option: `--outfmt 6 qseqid qlen sseqid slen length pident qcovhsp positive mismatch gaps evalue`.

The filter options are the same as for blastp and hmmsearch, as they are used at this step. The `--id` and `--score` options are mutually exclusive.

```
usage: set_caesar.py filter [-h] [-o] [-t] -c  -q  -d  [--id  | --score ] [--cov] [--min-len] [--max-len] [--tax] [--cluster-id] [--cluster-cov] [-n  | --cov-per-cluster ] [--gc] [-p] [-r] [-u]

options:
  -h, --help          show this help message and exit
  -o , --outdir       output directory [default: ./]
  -t , --threads      number of cpu threads [default: 6]

Mandatory inputs:
  -c , --config       the yaml config file
  -q , --query        set of reference sequences or hmm file
  -d , --data         directory containing tsv file from diamond blastp or .domtblout file from hmmsearch

Filter options:
  --id                retains only sequences above the specified percentage of sequence identity [default: 30.0]
  --score             retains only sequences above the specified full sequence score [default: 0.0]
  --cov               retains only sequences above the specified percentage of query cover or hmm profile cover [default: 80.0]
  --min-len           retains only sequences above the specified sequence length [default: 200]
  --max-len           retains only sequences below the specified sequence length [default: 200]
  --tax               Superkingdom filter, A: Archaea, B: Bacteria and E: Eukaryota [default: 'ABE']

Clustering options:
  --cluster-id        identity cutoff for the clustering [default: 80.0]
  --cluster-cov       minimum coverage of cluster member sequence

Candidates selection options:
  -n , --nb-cand      maximum number of candidate per cluster [default: 1]
  --cov-per-cluster   uses a percentage of each cluster as maximum number of candidates rather than a given number
  --gc                target GC percentage to decide between candidates [default: 50.0]

Phylogeny options:
  -p , --phylo        1: generate a msa and a phylogenetic tree, 0: does not perform the step [default: 1]
  -r , --reduce       1: builds the tree using only the reprensentative sequences of each cluster, 0: uses all the filtered sequences [default: 1]

Exclude some protein ids:
  Can be used to re-run pipeline and try to get other candidates

  -u , --update       File containing the list of proteins ids not to be selected as candidates
```

Example of Usage:

```
python ./CAESAR/set_caesar.py hmmsearch -q references_sequences.fasta -c config.yml -d data_directory
```

# Starts at the Clustering step

```
usage: set_caesar.py clustering [-h] [-o] [-t] -c  -q  [-d] -f  --sources  [--cluster-id] [--cluster-cov] [-n  | --cov-per-cluster ] [--gc] [-p] [-r] [-u]

options:
  -h, --help          show this help message and exit
  -o , --outdir       output directory [default: ./]
  -t , --threads      number of cpu threads [default: 6]

Mandatory inputs:
  -c , --config       the yaml config file
  -q , --query        set of reference sequences or hmm file
  -d , --data         file formatted as filetered_data.tsv returned by the filter step
  -f , --fasta-cand   multi fasta file
  --sources           file indicating the sources database of each sequences

Clustering options:
  --cluster-id        identity cutoff for the clustering [default: 80.0]
  --cluster-cov       minimum coverage of cluster member sequence

Candidates selection options:
  -n , --nb-cand      maximum number of candidate per cluster [default: 1]
  --cov-per-cluster   uses a percentage of each cluster as maximum number of candidates rather than a given number
  --gc                target GC percentage to decide between candidates [default: 50.0]

Phylogeny options:
  -p , --phylo        1: generate a msa and a phylogenetic tree, 0: does not perform the step [default: 1]
  -r , --reduce       1: builds the tree using only the reprensentative sequences of each cluster, 0: uses all the filtered sequences [default: 1]

Exclude some protein ids:
  Can be used to re-run pipeline and try to get other candidates

  -u , --update       File containing the list of proteins ids not to be selected as candidates
```

# Starts at the Candidate Selection step

## options

```
usage: set_caesar.py selection [-h] [-o] [-t] -c  -q  [-d] -f  --sources  --clusters  [-n  | --cov-per-cluster ] [--gc] [-p] [-r] [-u]

options:
  -h, --help          show this help message and exit
  -o , --outdir       output directory [default: ./]
  -t , --threads      number of cpu threads [default: 6]

Mandatory inputs:
  -c , --config       the yaml config file
  -q , --query        set of reference sequences or hmm file
  -d , --data         file formatted as filetered_data.tsv returned by the filter step
  -f , --fasta-cand   multi fasta file
  --sources           file indicating the sources database of each sequences
  --clusters          clusters tsv file

Candidates selection options:
  -n , --nb-cand      maximum number of candidate per cluster [default: 1]
  --cov-per-cluster   uses a percentage of each cluster as maximum number of candidates rather than a given number
  --gc                target GC percentage to decide between candidates [default: 50.0]

Phylogeny options:
  -p , --phylo        1: generate a msa and a phylogenetic tree, 0: does not perform the step [default: 1]
  -r , --reduce       1: builds the tree using only the reprensentative sequences of each cluster, 0: uses all the filtered sequences [default: 1]

Exclude some protein ids:
  Can be used to re-run pipeline and try to get other candidates

  -u , --update       File containing the list of proteins ids not to be selected as candidates
```