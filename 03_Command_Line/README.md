# 03 - Essential Command-Line Operations

## 1. Viewing File Contents

Linux provides several commands to inspect the contents of text files directly through the terminal.

### Basic Commands

| Command | Function |
|---|---|
| `cat filename` | Displays the entire file. |
| `less filename` | Opens a file in an interactive viewer. |
| `head filename` | Displays the first 10 lines. |
| `head -n 3 filename` | Displays the first 3 lines. |
| `tail filename` | Displays the last 10 lines. |
| `tail -n 2 filename` | Displays the last 2 lines. |

### Understanding the Commands

- **cat:** Useful for displaying small text files and combining file contents.
- **less:** Allows navigation through large files without displaying everything at once. Press `q` to exit.
- **head:** Useful for inspecting the beginning of files.
- **tail:** Useful for inspecting the ending of files.

### Practical Exercise

Created a sample metadata file named `sample_info.txt` containing four breast tissue samples.

Commands practised:

```bash
cat sample_info.txt
less sample_info.txt
head sample_info.txt
head -n 3 sample_info.txt
tail sample_info.txt
tail -n 2 sample_info.txt
```

### Relevance to Bioinformatics

These commands are useful for inspecting sequencing files, sample metadata, gene lists, and analysis logs. They allow researchers to examine specific portions of large datasets efficiently.

## 2. Output Redirection and Pipes

| Operator | Function |
|---|---|
| `>` | Redirects output into a file, replacing existing contents. |
| `>>` | Appends output to the end of an existing file. |
| `|` | Passes the output of one command as input to another. |

### Practical Examples

```bash
cat sample_info.txt > sample_backup.txt
echo "S5 Breast Control" >> sample_backup.txt
cat gene_list.txt | tr 'a-z' 'A-Z'
```

## 3. Counting and Comparing Files

### Word Count – `wc`

The `wc` command counts lines, words and bytes in a file.

| Command | Function |
|---|---|
| `wc sample_info.txt` | Counts lines, words and bytes. |
| `wc -l sample_info.txt` | Counts the number of lines. |
| `wc -w sample_info.txt` | Counts the number of words. |
| `wc -c sample_info.txt` | Counts the number of bytes. |

### File Comparison – `diff`

The `diff` command compares two files and displays the differences between them.

**Example:**

```bash
diff sample_info.txt sample_backup.txt
```

Example output:

```text
5a6
> S5    Breast    Control
```

**Interpretation:**
- `5` refers to line 5 in the first file.
- `a` indicates that a line was added.
- `6` refers to line 6 in the second file.
- `>` identifies the additional line.

This showed that the backup file contained an additional sample record (S5).

## 4. Sorting and Removing Duplicates

### Sorting – `sort`

| Command | Function |
|---|---|
| `sort gene_list.txt` | Sorts lines alphabetically. |
| `sort -r gene_list.txt` | Sorts lines in reverse alphabetical order. |

### Removing Duplicates – `uniq`

| Command | Function |
|---|---|
| `uniq gene_list.txt` | Removes consecutive duplicate lines. |
| `sort gene_list.txt \| uniq` | Sorts lines and removes duplicates. |
| `sort gene_list.txt \| uniq -c` | Counts occurrences of each unique line. |

**Important:** `uniq` only removes adjacent duplicates. Sorting first brings identical entries together.

## 5. Extracting Columns – `cut`

The `cut` command extracts specific fields or columns from a file.

| Command | Function |
|---|---|
| `cut -f 1 sample_info_tab.txt` | Extracts the first tab-separated field. |
| `cut -f 2 sample_info_tab.txt` | Extracts the second field. |
| `cut -f 3 sample_info_tab.txt` | Extracts the third field. |
| `cut -f 1,3 sample_info_tab.txt` | Extracts the first and third fields. |
| `cut -f 1-2 sample_info_tab.txt` | Extracts the first two fields. |
| `cut -d ' ' -f 1 sample_info.txt` | Extracts the first field using a space delimiter. |

- `-d` specifies the delimiter.
- `-f` specifies the field number.

By default, `cut -f` uses tabs as delimiters.

## 6. Character Translation – `tr`

The `tr` command translates or replaces characters.

**Example:**

```bash
cat gene_names.txt | tr 'a-z' 'A-Z'
```

Converts lowercase gene names into uppercase.

Input:

```text
tp53
egfr
brca1
```

Output:

```text
TP53
EGFR
BRCA1
```

## 7. Relevance to Bioinformatics

These commands are useful for:

- Inspecting sequencing files and sample metadata.
- Counting records in biological datasets.
- Comparing different versions of files.
- Sorting gene lists and identifying duplicate entries.
- Extracting specific columns from tab-separated datasets.
- Standardising text and gene names.
- Combining commands to create simple data-processing workflows.
