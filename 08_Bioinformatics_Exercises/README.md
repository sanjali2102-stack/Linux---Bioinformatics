# Bioinformatics Exercises Using Linux

## Overview

This section applies Linux command-line skills to real biological sequence data. It covers the retrieval and analysis of human RefSeq transcript sequences in FASTA format and quality assessment of sequencing reads in FASTQ format using FastQC.

The objective was to practise sequence handling, text processing, basic sequence statistics, file management and quality control using Linux.

## Project Directory Structure

The project is organised as follows:

```text
08_Bioinformatics_Exercises/
│
├── README.md
├── human_gene_transcripts.fasta
├── TP53.fasta
│
└── fastq_data/
    ├── SRR020192.fastq
    ├── SRR020192_fastqc.html
    └── SRR020192_fastqc.zip
```

---

# Exercise 1: FASTA Sequence Analysis

## 1. Dataset

Human RefSeq mRNA transcript sequences were retrieved from the NCBI Nucleotide database using NCBI E-utilities.

Three human transcripts were selected:

| Gene | RefSeq Accession | Transcript |
|---|---|---|
| TP53 | NM_000546.6 | Variant 1 |
| BRCA1 | NM_007294.4 | Variant 1 |
| EGFR | NM_005228.5 | Variant 1 |

## 2. Downloading the sequences

The `wget` command was used to download the sequences in FASTA format.

```bash
wget -O human_gene_transcripts.fasta "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=nuccore&id=NM_000546.6,NM_007294.4,NM_005228.5&rettype=fasta&retmode=text"
```

## 3. Inspecting the FASTA file

The following commands were used to inspect the downloaded file:

```bash
head -n 8 human_gene_transcripts.fasta
```

Displays the first eight lines of the file.

```bash
grep "^>" human_gene_transcripts.fasta
```

Displays FASTA headers containing sequence identifiers and descriptions.

```bash
grep -c "^>" human_gene_transcripts.fasta
```

Counts the number of sequences. The result was 3.

```bash
wc -l human_gene_transcripts.fasta
```

Counts the total number of lines. The result was 286.

## 4. Calculating sequence lengths using AWK

AWK was used to calculate the nucleotide length of each transcript.

```bash
awk '/^>/ {if (name) print name, seq_length; name=$0; seq_length=0; next} {seq_length+=length($0)} END {print name, seq_length}' human_gene_transcripts.fasta
```

Results:

| Gene | Transcript Length |
|---|---:|
| TP53 | 2,512 nt |
| BRCA1 | 7,088 nt |
| EGFR | 9,905 nt |

These values represent the lengths of the retrieved mRNA transcripts, including their untranslated regions (UTRs), rather than only their protein-coding regions.

## 5. Calculating GC content

GC content represents the percentage of guanine (G) and cytosine (C) nucleotides in a sequence.

The following AWK script was used:

```bash
awk '
/^>/ {
    if (name != "") {
        printf "%s\t%d\t%.2f%%\n", name, total, (gc/total)*100
    }
    name=$0
    gc=0
    total=0
    next
}
{
    gc += gsub(/[GC]/, "&")
    total += length($0)
}
END {
    if (name != "")
        printf "%s\t%d\t%.2f%%\n", name, total, (gc/total)*100
}' human_gene_transcripts.fasta
```

Results:

| Gene | Length (nt) | GC Content |
|---|---:|---:|
| TP53 | 2,512 | 53.38% |
| BRCA1 | 7,088 | 41.77% |
| EGFR | 9,905 | 47.78% |

The results demonstrate differences in nucleotide composition among the three transcripts.

## 6. Extracting an individual sequence

The TP53 transcript was extracted from the multi-sequence FASTA file into a separate file.

```bash
awk '/^>NM_000546.6/ {p=1} /^>/ && !/^>NM_000546.6/ {p=0} p' human_gene_transcripts.fasta > TP53.fasta
```

The extracted sequence was verified using:

```bash
grep "^>" TP53.fasta
```

Its length was checked using:

```bash
awk '!/^>/ {total += length($0)} END {print "TP53 sequence length:", total, "nt"}' TP53.fasta
```

The resulting TP53 transcript was 2,512 nucleotides long.

---

# Exercise 2: FASTQ Quality Control Using FastQC

## 1. Dataset

A publicly available sequencing dataset, SRR020192, was downloaded from the European Nucleotide Archive (ENA).

The dataset is associated with Roche 454 GS FLX sequencing of California sea lion-associated viral material.

The compressed FASTQ file was approximately 1.7 MB and was extracted before analysis.

## 2. Downloading and extracting the FASTQ file

A separate directory was created to store the sequencing data.

```bash
mkdir fastq_data
cd fastq_data
```

The dataset was downloaded using:

```bash
wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR020/SRR020192/SRR020192.fastq.gz -O SRR020192.fastq.gz
```

The downloaded file was checked using:

```bash
file SRR020192.fastq.gz
```

The compressed file was then extracted:

```bash
gunzip SRR020192.fastq.gz
```

This produced the file `SRR020192.fastq`.

## 3. Understanding FASTQ format

Unlike FASTA, FASTQ files contain both nucleotide sequences and their corresponding per-base quality scores.

Each FASTQ record consists of four lines:

1. **Identifier:** Begins with `@` and identifies the sequencing read.
2. **Sequence:** Contains the nucleotide sequence.
3. **Separator:** Begins with `+`.
4. **Quality scores:** Encodes the quality of each nucleotide using ASCII characters.

Quality scores are commonly represented using the Phred scale:

Q = -10 log10(P error)

Examples:

| Phred Score | Probability of Error | Accuracy |
|---|---:|---:|
| Q10 | 10% | 90% |
| Q20 | 1% | 99% |
| Q30 | 0.1% | 99.9% |
| Q40 | 0.01% | 99.99% |

## 4. FASTA versus FASTQ

| Feature | FASTA | FASTQ |
|---|---|---|
| Stores | Nucleotide or amino acid sequences | Sequences and quality scores |
| Header | Starts with `>` | Starts with `@` |
| Quality scores | Not included | Included |
| Common applications | Reference sequences and gene sequences | Raw sequencing reads |

## 5. Inspecting and counting sequencing reads

The first eight lines were inspected using:

```bash
head -n 8 SRR020192.fastq
```

The total number of lines was counted using:

```bash
wc -l SRR020192.fastq
```

The output was 167,568 lines.

Since each FASTQ read consists of four lines:

Number of reads = 167,568 / 4 = 41,892

Therefore, the dataset contained 41,892 sequencing reads.

## 6. Running FastQC

FastQC was used to assess the quality and characteristics of the sequencing reads.

```bash
fastqc SRR020192.fastq
```

The analysis generated two output files:

- `SRR020192_fastqc.html` – interactive HTML quality-control report.
- `SRR020192_fastqc.zip` – compressed folder containing the underlying report files and data.

The HTML report was opened using:

```bash
explorer.exe SRR020192_fastqc.html
```

## 7. FastQC results and interpretation

FastQC evaluates multiple aspects of sequencing data. The following observations were recorded from the report.

| FastQC Module | Result | Observation and Interpretation |
|---|---|---|
| Basic Statistics | PASS | 41,892 reads and approximately 7.7 Mbp of sequence data were analysed. Overall GC content was 48%. |
| Per-base Sequence Quality | PASS | Most positions showed high median quality scores, approximately Q35–37. |
| Per-sequence Quality Scores | PASS | Most reads had high overall quality scores, with relatively few low-quality reads. |
| Per-base Sequence Content | FAIL | Nucleotide proportions varied considerably across read positions, indicating strong sequence-composition bias. |
| Per-sequence GC Content | FAIL | The observed GC distribution differed from FastQC's expected theoretical distribution. |
| Per-base N Content | WARNING | A local increase in unidentified bases (N) was observed around positions 195–200. |
| Sequence Length Distribution | WARNING | Read lengths varied from approximately 40 to 280 bp, with prominent peaks around 130 and 260 bp. |
| Sequence Duplication Levels | FAIL | A high level of sequence duplication was observed. Approximately 4.75% of the original sequences remained after deduplication according to the report. |
| Overrepresented Sequences | FAIL | Several sequences occurred at unusually high frequencies. FastQC reported no matches for these sequences in its contaminant reference database. |
| Adapter Content | PASS | No appreciable levels of the known adapter sequences tested by FastQC were detected. |

## 8. Understanding FastQC quality categories

FastQC uses three categories to indicate whether a particular quality-control module follows its expected pattern.

- **PASS:** The module did not identify an unusual pattern according to its assessment criteria.
- **WARNING:** The module detected a pattern that may require further investigation.
- **FAIL:** The observed pattern deviated substantially from the expected pattern.

These categories are automated indicators, not definitive judgments of whether sequencing data are usable or unusable.

For example, a FAIL in the GC-content or duplication module does not automatically establish contamination. The biological composition of the sample, sequencing technology and library preparation can influence these patterns.

## 9. Overall interpretation

The FastQC report showed that the dataset had generally high base-calling quality, as indicated by the per-base and per-sequence quality modules.

However, several modules flagged unusual sequence characteristics:

- Strong nucleotide composition bias was observed across read positions.
- The GC distribution differed from the expected model.
- High sequence duplication and overrepresented sequences were detected.
- A local increase in unidentified nucleotides was observed.
- Read lengths were variable.

These findings do not automatically indicate that the dataset is unusable or contaminated. Sequence composition, duplication and read-length patterns can depend on the biological sample, sequencing technology and library preparation method.

FastQC's "No Hit" result means that the overrepresented sequences did not match the contaminant sequences in its reference database. It does not independently establish their biological origin.

The absence of appreciable adapter content was a favourable observation. Further investigation, such as comparison with an appropriate reference genome or sequence database, would be required to identify the origin of the overrepresented reads.

**Sequencing platform and quality encoding:** The dataset is associated with Roche 454 GS FLX sequencing. FastQC's reported Sanger/Illumina 1.9 quality encoding refers to the Phred+33 representation of quality scores, not the sequencing instrument used to generate the reads.

---

# Limitations and Future Scope

The exercises focused on basic sequence handling and initial quality assessment. They provide a foundation for more advanced bioinformatics workflows.

Possible extensions include:

- Identifying overrepresented sequences using sequence alignment or database searches.
- Trimming low-quality bases and adapters where necessary.
- Performing sequence alignment against an appropriate reference.
- Comparing sequence composition and quality before and after preprocessing.
- Exploring additional bioinformatics tools such as BLAST and sequence alignment software.

These additional analyses have not been performed as part of the current exercises.

---

# Skills Demonstrated

- Downloading biological sequence data from public databases.
- Handling FASTA and FASTQ files using Linux.
- Inspecting and counting sequence records.
- Extracting individual sequences from multi-FASTA files.
- Calculating nucleotide sequence lengths and GC content using AWK.
- Understanding Phred quality scores.
- Running FastQC and interpreting its quality-control modules.
- Organising biological datasets and analysis outputs using directories and files.
- Interpreting basic sequencing quality-control results.

# Tools and Resources Used

- Ubuntu Linux (WSL2)
- NCBI Nucleotide database and E-utilities
- European Nucleotide Archive (ENA)
- wget, grep, head, wc, awk and gunzip
- FastQC v0.12.1

## Data Sources

- [NCBI Nucleotide – TP53 (NM_000546.6)](https://www.ncbi.nlm.nih.gov/nuccore/NM_000546.6)
- [NCBI Nucleotide – BRCA1 (NM_007294.4)](https://www.ncbi.nlm.nih.gov/nuccore/NM_007294.4)
- [NCBI Nucleotide – EGFR (NM_005228.5)](https://www.ncbi.nlm.nih.gov/nuccore/NM_005228.5)
- [ENA – SRR020192](https://www.ebi.ac.uk/ena/browser/view/SRR020192)
- [FastQC Documentation](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/)
