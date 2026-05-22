Since `stung` is a Python library, any module / function can be called in a script. The `run_stung.py` script included under `scripts/` directory should cover the most basic use case where syntenic breaks are detected based on gene annotations on two different haplotypes.

## Preparing input data for `run_stung.py`

The script takes a CSV file as an input where each line specifies a chromosome (or contig, if you are working with less finished assembly), and the gene annotations for the two haplotypes, for example:

```
chr1,[path-to-chr1-MAT-annotation-file],[path-to-chr1-PAT-annotation-file]
```

Typically, most annotations come in one large gff/gtf formatted file with several chromosomes. Here are some useful linux commands to explore which chromosomes are available and split them by haplotype-resolved chromosomes:

```
$ in_file=[input-annotation-file]
$ awk -F'\t' '{ print $1 }' $in_file | sort | uniq > chroms.lst
```

You should examine the resulting `chroms.lst`, depending on how the original input annotation is structured, you can choose to further split this list by haplotype (e.g., MATERNAL vs. PATERNAL) prior to splitting the annotation file by chromosome. We assume two different haplotypes of the same chromosome are distinguishable by name.

Given this list of chromosomes, run:

```
$ while IFS= read -r chrom; do awk -F'\t' '$1 == "'"$chrom"'"' $in_file > "${chrom}.gff" done < chroms.lst
``` 

This will create several annotation files containing just the entries for each distinct chromosome entry in the original annotation.

Then, you need to prepare a CSV file with three columns (`chrom`, `file_path_1`, `file_path_2`). See `data/run_stung_input.sample.csv` file for reference. The file paths represent where the splitted annotation files are located (full file paths, not relative), so `file_path_1` could be the maternal chr1 gene annotation and `file_path_2` the paternal chr1 gene annotation.
