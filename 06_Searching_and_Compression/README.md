# Section 6: Searching and Compression

## 1. Searching Text Using grep

The `grep` command is used to search for specific words, patterns or sequences of characters inside files.

It is useful in bioinformatics for identifying specific gene names, sample identifiers and keywords in datasets.

**Basic syntax:**

```bash
grep "pattern" filename
```

Example:

```bash
grep "TP53" genes.txt
```

This displays all lines containing `TP53`.

### Useful grep Options

| Command | Function |
|---|---|
| `grep -i` | Performs case-insensitive searching |
| `grep -n` | Displays matching lines with their line numbers |
| `grep -e` | Allows searching for multiple patterns |
| `grep -r` | Searches recursively through files in a directory |
| `grep -v` | Displays lines that do not match the pattern |
| `grep -c` | Counts the number of matching lines |
| `grep -w` | Searches for complete words only |

**Examples:**

Case-insensitive search:

```bash
grep -i "tp53" genes.txt
```

Display line numbers:

```bash
grep -n "TP53" genes.txt
```

Search for multiple genes:

```bash
grep -e "TP53" -e "BRCA1" genes.txt
```

Search recursively through a directory:

```bash
grep -r "TP53" .
```

Exclude matching lines:

```bash
grep -v "TP53" genes.txt
```

Count matching lines:

```bash
grep -c "TP53" genes.txt
```

Search for a complete word:

```bash
grep -w "BRCA1" gene_variants.txt
```

## 2. Finding Files and Directories Using find

The `find` command is used to locate files and directories based on their names, types, extensions and sizes.

**Basic syntax:**

```bash
find location -name "filename"
```

Examples:

Find a specific file:

```bash
find . -name "genes.txt"
```

Find all text files:

```bash
find . -name "*.txt"
```

The wildcard `*` represents any sequence of characters.

### Finding Files by Type

Find directories only:

```bash
find . -type d
```

Find regular files only:

```bash
find . -type f
```

### Case-Insensitive File Searching

The `-iname` option ignores differences between uppercase and lowercase letters.

```bash
find . -iname "GENES.TXT"
```

### Finding Files by Size

Find files larger than zero bytes:

```bash
find . -type f -size +0c
```

Some useful size expressions:

| Expression | Meaning |
|---|---|
| `+0c` | Larger than 0 bytes |
| `-100c` | Smaller than 100 bytes |
| `100c` | Exactly 100 bytes |

### Combining Search Conditions

Multiple conditions can be combined in one `find` command.

```bash
find . -type f -name "*.txt" -size +0c
```

This locates regular files that have a `.txt` extension and are larger than zero bytes.

## 3. Advanced Text Searching Using grep

Additional `grep` options allow more specific filtering and analysis of text files.

**Excluding patterns:**

```bash
grep -v "TP53" genes.txt
```

Displays all lines except those containing `TP53`.

**Counting matching lines:**

```bash
grep -c "EGFR" genes.txt
```

Displays the number of lines containing `EGFR`.

Note: `grep -c` counts matching lines, not every individual occurrence if multiple matches appear on the same line.

**Matching complete words:**

```bash
grep -w "BRCA1" gene_variants.txt
```

Matches `BRCA1` as a complete word rather than as part of longer strings such as `BRCA10` or `BRCA1A`.

## 4. File Compression Using gzip

The `gzip` command compresses files to reduce their storage size.

Example:

```bash
gzip genes.txt
```

This creates a compressed file called `genes.txt.gz`.

By default, the original uncompressed file is replaced by the compressed version.

To inspect the compressed file:

```bash
file genes.txt.gz
```

To check its size:

```bash
ls -lh genes.txt.gz
```

The `-h` option displays file sizes in a human-readable format.

## 5. Decompressing Files Using gunzip

The `gunzip` command decompresses gzip-compressed files and restores their original form.

Example:

```bash
gunzip genes.txt.gz
```

This restores `genes.txt` and removes the compressed `.gz` file by default.

To verify:

```bash
ls -lh
```

### Difference Between gzip and gunzip

| Command | Function |
|---|---|
| `gzip filename` | Compresses a file |
| `gunzip filename.gz` | Decompresses a file |

## 6. Creating and Extracting Archives Using tar

The `tar` command is used to combine multiple files and directories into a single archive.

Unlike `gzip`, the basic `tar` command packages files without necessarily compressing them.

### Creating a TAR Archive

```bash
tar -cvf gene_data.tar genes.txt genes2.txt
```

Explanation of options:

| Option | Function |
|---|---|
| `-c` | Creates a new archive |
| `-v` | Displays filenames during the operation |
| `-f` | Specifies the archive filename |

This creates `gene_data.tar` containing both gene files.

### Listing Archive Contents

```bash
tar -tf gene_data.tar
```

The `-t` option displays the contents of an archive without extracting them.

### Extracting a TAR Archive

Create a destination directory:

```bash
mkdir extracted_genes
```

Extract the archive:

```bash
tar -xvf gene_data.tar -C extracted_genes
```

Explanation:

| Option | Function |
|---|---|
| `-x` | Extracts files |
| `-v` | Displays extracted filenames |
| `-f` | Specifies the archive filename |
| `-C` | Specifies the destination directory |

Verify the extracted files:

```bash
ls extracted_genes
```

### Creating a Compressed TAR Archive

A TAR archive can also be compressed using gzip.

```bash
tar -czvf gene_data.tar.gz genes.txt genes2.txt
```

Here, `-z` enables gzip compression.

| Option | Function |
|---|---|
| `-c` | Create archive |
| `-z` | Compress using gzip |
| `-v` | Display filenames |
| `-f` | Specify archive filename |

This creates a compressed archive with the `.tar.gz` extension.

### Listing Contents of a Compressed Archive

```bash
tar -tzvf gene_data.tar.gz
```

This displays the contents and detailed file information without extracting the archive.

### Extracting a Compressed TAR Archive

Create a destination directory:

```bash
mkdir compressed_extracted
```

Extract the archive:

```bash
tar -xzvf gene_data.tar.gz -C compressed_extracted
```

Here, `-z` handles gzip decompression while `-x` extracts the archived files.

Verify:

```bash
ls compressed_extracted
```

## 7. Practical Applications in Bioinformatics

Searching and compression commands are useful in computational biology for:

- Searching gene names, identifiers and keywords in biological datasets.
- Locating specific files and directories within large project folders.
- Filtering unwanted entries from gene lists and analysis outputs.
- Counting occurrences of specific genes or identifiers.
- Compressing large sequencing datasets to reduce storage requirements.
- Creating archives to organise and transfer multiple files together.
- Extracting compressed reference genomes, sequencing files and other biological datasets.
