# 02 - File and Directory Management

## 1. Introduction

Linux provides commands to create, organise, inspect, copy, move and delete files and directories.

These operations are essential for managing datasets and maintaining organised bioinformatics workflows.

## 2. Creating Directories - mkdir

The `mkdir` command stands for make directory.

*Syntax:*
`mkdir directory_name`

| Command | Function |
|---|---|
| `mkdir Folder1` | Creates a single directory. |
| `mkdir Folder1 Folder2` | Creates multiple directories. |
| `mkdir -p Folder1/Folder2` | Creates nested directories, including missing parent directories. |

## 3. Creating Files - touch

The `touch` command creates empty files.

*Syntax:*
`touch filename`

Examples:

```bash
touch sample.txt
touch file1.txt file2.txt file3.txt
```

Files can also be created directly inside existing directories by specifying their paths.

Example:

```bash
touch Raw_Data/sample1.fastq
```

## 4. Listing Directory Contents - ls -R

The `ls -R` command displays directory contents recursively, including files inside subdirectories.

*Example:*

```bash
ls -R
```

## 5. Practical Exercise

### Step 1: Create a practice directory

```bash
mkdir File_Management_Practice
cd File_Management_Practice
```

### Step 2: Create subdirectories

```bash
mkdir Raw_Data Processed_Data Results
```

### Step 3: Create empty FASTQ files

```bash
touch Raw_Data/sample1.fastq Raw_Data/sample2.fastq Raw_Data/sample3.fastq
```

### Step 4: Create processed FASTQ files

```bash
touch Processed_Data/sample1_filtered.fastq Processed_Data/sample2_filtered.fastq
```

### Step 5: Create a results file

```bash
touch Results/differential_expression.csv
```

### Step 6: Inspect the directory structure

```bash
ls -R
```

## 6. Practical Observations

- Successfully created a main practice directory.
- Created three subdirectories: Raw_Data, Processed_Data and Results.
- Created three empty FASTQ files in Raw_Data.
- Created two empty FASTQ files in Processed_Data.
- Created an empty differential_expression.csv file in Results.
- Used `ls -R` to inspect the complete directory structure.

## 7. Relevance to Bioinformatics

File and directory management is essential for organising computational biology projects.

For example:
- Raw_Data stores original sequencing files.
- Processed_Data stores quality-filtered sequencing files.
- Results stores output files such as differential expression tables.

This organisation helps maintain structured and reproducible bioinformatics workflows.

## 8. Inspecting Files - file and stat

### The file Command

The `file` command identifies the type of a file by examining its contents and file format information.

*Syntax:*

```bash
file filename
```

*Example:*

```bash
file Raw_Data/sample1.fastq
```

Output: `empty`

Since the FASTQ file was created using `touch`, it contains no data.

### The stat Command

The `stat` command displays detailed metadata about files and directories.

*Syntax:*

```bash
stat filename
```

Information displayed includes:
- File type and size
- Number of allocated blocks
- Inode number
- Hard link count
- Permissions
- Owner and group
- Access, modification and metadata change timestamps
- Birth time, if supported by the filesystem

### Understanding Important Metadata

| Field | Meaning |
|---|---|
| Size | Size of the file or directory in bytes |
| Blocks | Number of allocated filesystem blocks |
| Inode | Filesystem identifier for the file |
| Links | Number of hard links |
| Access | Last access timestamp |
| Modify | Last content modification timestamp |
| Change | Last metadata change timestamp |
| Birth | Creation timestamp, if supported |

### Practical Exercise

```bash
file Raw_Data/sample1.fastq
stat Raw_Data/sample1.fastq
file Results/differential_expression.csv
stat Results/differential_expression.csv
stat Raw_Data
```

### Practical Observations

- The FASTQ and CSV files were identified as empty files.
- Their sizes were 0 bytes.
- The `stat` command displayed detailed metadata.
- The Raw_Data directory was identified as a directory with a reported size of 4096 bytes.
- The directory and regular file had different permissions and link counts.

### Relevance to Bioinformatics

The `file` command helps identify file formats, while `stat` provides information about file size, ownership, permissions and timestamps.

These commands are useful when checking sequencing datasets, verifying file properties and troubleshooting computational workflows.

## 9. Copying Files and Directories - cp

The `cp` command is used to copy files and directories from one location to another. The original files remain unchanged.

### Syntax

```bash
cp source destination
```

### Important Variations

| Command | Function |
|---|---|
| `cp file1 file2` | Copies a file with a new name. |
| `cp file1 directory/` | Copies a file into a directory. |
| `cp -r Folder1 Folder2` | Copies a directory and its contents recursively. |
| `cp -v file1 directory/` | Displays details of the copying operation. |
| `cp -i file1 directory/` | Prompts before overwriting an existing file. |

### Practical Exercises

*1. Copy a FASTQ file into Processed_Data*

```bash
cp Raw_Data/sample1.fastq Processed_Data/
```

*2. Copy a file with a different name*

```bash
cp Raw_Data/sample2.fastq Processed_Data/sample2_copy.fastq
```

*3. Copy using verbose mode*

```bash
cp -v Raw_Data/sample3.fastq Processed_Data/
```

*4. Copy an entire directory*

```bash
cp -r Raw_Data Raw_Data_Backup
```

*5. Inspect the backup*

```bash
ls -R Raw_Data_Backup
```

### Practical Observations

- Copied individual FASTQ files into Processed_Data.
- Created a copy with a different filename.
- Used the `-v` option to display copy information.
- Used `-r` to copy an entire directory.
- Verified that the original and backup directories contained the same three files.

### Relevance to Bioinformatics

The cp command is useful for creating backup datasets and maintaining separate working copies of sequencing files.

Preserving original raw sequencing data is important because it allows researchers to repeat analyses without modifying their original datasets.

## 10. Moving and Renaming Files - mv

The `mv` command is used to move files and directories from one location to another or rename them.

Unlike `cp`, the `mv` command relocates the original file instead of creating a duplicate.

### Syntax

```bash
mv source destination
```

### Important Variations

| Command | Function |
|---|---|
| `mv file1 directory/` | Moves a file into a directory. |
| `mv oldname newname` | Renames a file. |
| `mv -i file1 directory/` | Prompts before overwriting. |
| `mv -v file1 directory/` | Displays details of the move operation. |

### Practical Exercises

*1. Move a FASTQ file*

```bash
mv Raw_Data/sample1.fastq Results/
```

*2. Rename a CSV file*

```bash
mv Results/differential_expression.csv Results/gene_expression_results.csv
```

*3. Rename a FASTQ file*

```bash
mv Raw_Data/sample2.fastq Raw_Data/sample2_RNAseq.fastq
```

*4. Move and rename simultaneously*

```bash
mv Raw_Data/sample3.fastq Processed_Data/sample3_final.fastq
```

*5. Move an entire directory*

```bash
mv Raw_Data_Backup Results/
```

### Practical Observations

- Moved individual FASTQ files between directories.
- Renamed CSV and FASTQ files.
- Moved and renamed a file in a single operation.
- Relocated an entire backup directory using `mv`.
- Verified file locations using `ls` and `ls -R`.

### Relevance to Bioinformatics

The mv command helps organise sequencing datasets, relocate processed files and arrange computational analysis outputs into appropriate directories.

## 11. Removing Files and Directories

Linux provides commands to remove files and directories.

### Important Commands

| Command | Function |
|---|---|
| `rm filename` | Deletes a file. |
| `rm -i filename` | Requests confirmation before deleting. |
| `rm -v filename` | Displays the deletion operation. |
| `rmdir directory` | Removes an empty directory. |
| `rm -r directory` | Removes a directory and its contents recursively. |

### Practical Exercises

**1. Create and delete a temporary file**

```bash
touch Results/temp_file.txt
rm Results/temp_file.txt
```

**2. Remove an empty directory**

```bash
mkdir Empty_Test
rmdir Empty_Test
```

**3. Remove a non-empty directory**

```bash
mkdir Delete_Test
touch Delete_Test/test.txt
rm -r Delete_Test
```

### Practical Observations

- Successfully deleted a temporary text file.
- Removed an empty directory using `rmdir`.
- Removed a non-empty directory and its contents using `rm -r`.
- Verified deletion using `ls`.

### Relevance to Bioinformatics

Removing unnecessary temporary files and directories helps maintain organised computational projects and manage storage efficiently.

Care must be taken when deleting files because `rm` generally does not move them to a recycle bin.
