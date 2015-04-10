# Main help

    java -jar SequenceMatcher.jar -h
    usage: SequenceMatcher [-h] [--version] {match,convert} ...
    
##  Description
`SequenceMatcher` answers the question: _How similar is each sequences in file A to each sequence in file B_. Optionally it performs global or local alignment.

By default, each sequence in file A is _matched_ to each sequence in B and a number of distance metrics are returned along with the best global alignment. This means that the number of records in output is exactly _# sequences in A_ X _# sequences in B_ X 2, regardless of how different the sequences are (x2 because by default both forward and reverse complement are matched). Also, if a sequence in A matches a sequence in B equally well at multiple locations only one record is returned. 
    
## Output

**sam** format or tabular with header and columns:

1. `seq_A` Name of sequence A (_reference_ in SAM parlance)
2. `seq_B` Name of sequence B (_read_ in SAM parlance)
3. `strand` Strand: + if sequence B is matched as is; - if B is rev comp'd) 
4. `LD` Levenshtein distance
5. `HD` Hamming distance
6. `JWD` Jaro-Winkler diastance
7. `len_A` Length of sequence A
8. `len_B` Length of sequence B
9. `pos` Position of the match as leftmost position of sequence B on A.
10. `NM` Edit distance from local or global alignment
11. `aln_score` Alignment score
12. `n_ident` No. of bases identical
13. `n_sim` No. of bases similar
14. `pct_ident` Percentage identity
15. `len_aln` Alignment length
16. `alnA` Length of alignment A
17. `alnB` Length of alignment B

Metrics from `pos` onwards are available only when alignment is performed.

## Example 

    java -jar SequenceMatcher.jar match -a seqA.fa -b seqB.fa
    
    java -jar SequenceMatcher.jar match -a seqA.fa -b seqB.fa -o sam \
    | samtools view -Sb - > aln.bam
    
## Notes & TODO

Names of fasta sequences must be unique within file.
LD, HD, JWD, len_A, and len_B are computed on the raw input sequences NOT on the aligned sequences
so they are independent on the alignment method chosen.
    
Todo: Option to customize RG tag

Todo: Read fastq files and output quality scores, although scores are not used.

Todo: Support alternative scoring matrices.

Todo: If `-b` file is `null`, match the `a` file against itself. Match only distinct pairs of sequences. _I.e._ `seq_n` vs `seq_m` but skip `seq_m` vs `seq_n`. Also exclude matching a sequence against itself on the same strand. This is the python code to generate pairs of elements from a list:

    lst= ['a', 'b', 'c', 'd', 'e']
    pairs= []
    for i in range(len(lst)-1):
        for j in range(i, (len(lst))):
            pairs.append((lst[i], lst[j]))

# Help for "match" subprogram

    java -jar SequenceMatcher.jar match -h
    usage: SequenceMatcher match [-h] -a A -b B [-m {LD,HD}] [-nm NM] [-norc]
           [-aln {none,global,local}] [-noLD] [-noJWD] [-of {tab,sam}]
    
    Main program to perform matching and alignment.
    
    optional arguments:
      -h, --help             show this help message and exit
      -a A, --a A            Fasta file 'A'; can be gzip'd. Use '-' to read from
                             stdin. In SAM format this is 'Reference'
      -b B, --b B            Fasta file 'B'; can be gzip'd. Use '-' to read from
                             stdin. In SAM format these are 'Reads'
      -m {LD,HD}, --method {LD,HD}
                             Method to determine the threshold edit distance: LD
                             (Levenshtein, default) or HD (Hamming)
                             Hamming is much faster.
      -nm NM, --nm NM        Maximum edit distance to output a match. If -1
                             (default) all sequence pairs are returned.
      -norc, --norc          Do not reverse complement the sequences in file A.
                             I.e. only match sequences as they are.
      -aln {none,global,local}, --aln {none,global,local}
                             Method to align sequences. Choose none to skip
                             alignment. Default: global
      -noLD, --noLD          Do not compute Levenshtein distance (faster).
      -noJWD, --noJWD        Do not compute Jaro-Winkler distance (faster).
      -of {tab,sam}, --outfmt {tab,sam}
                             Output format. 'tab': Tab delim (see above); 'sam'
                             SAM format

# Help for "convert" subprogram

    java -jar SequenceMatcher.jar convert -h
    usage: SequenceMatcher convert [-h] -i INPUT [-of {sam}] [-a A]
    
    Convert tab to sam and viceversa
    
    optional arguments:
      -h, --help             show this help message and exit
      -i INPUT, --input INPUT
                             Input file to convert. can be gzip'd. Use '-' to read from stdin.
      -of {sam}, --outfmt {sam}
                             Output format. 'sam' converts tabular to sam and it is currently the only output format supported.
      -a A, --a A            Used for converting tab to sam: Reference fasta file aka as 'a'  file;  can  be  gzip'd. Use '-' to read from stdin. If not given the
                             output sam will be header-less.

