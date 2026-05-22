stung is a Python library, any module or function can be called directly in a script. `scripts/run_stung.py` covers the most basic use case: detecting syntenic breaks from gene annotations on two haplotypes.

## Preparing input for run_stung.py

The script takes a CSV file where each row specifies a chromosome and the gene annotation files for the two haplotypes for that chromosome:

```
chr1,[path-to-h0-annotation],[path-to-h1-annotation]
```

Most annotations come as a single GFF/GTF file covering several chromosomes so we start by listing chromosomes in the input annotation:

```
$ in_file=[input-annotation-file]
$ awk -F'\t' '{ print $1 }' $in_file | sort | uniq > chroms.lst
```

Examine `chroms.lst`. If the annotation encodes haplotype in the chromosome name (e.g., chr1_MATERNAL vs. chr1_PATERNAL), you can optionally filter the list to one haplotype before proceeding.

Next, split the annotation:

```
$ while IFS= read -r chrom; do
    awk -F'\t' '$1 == "'"$chrom"'"' $in_file > "${chrom}.gff"
done < chroms.lst
```

Finally, create a CSV file with three columns (`chrom`, `h0_filepath`, `h1_filepath`) where each file path is absolute. See `data/run_stung_input.sample.csv` for reference.
