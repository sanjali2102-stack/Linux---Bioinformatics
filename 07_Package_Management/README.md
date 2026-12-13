# 07. Package Management in Linux

## 1. Introduction to Package Management

A package manager is a tool used to install, update, upgrade and remove software in a Linux operating system.

Ubuntu uses **APT (Advanced Package Tool)** to manage software packages.

APT downloads packages from configured software repositories and automatically handles their dependencies.

## 2. Updating Package Lists

Command:

```bash
sudo apt update
```

- Refreshes the local package lists using information from configured repositories.
- Checks whether newer versions of packages are available.
- Does not install or upgrade packages by itself.

## 3. Listing Upgradeable Packages

Command:

```bash
apt list --upgradable
```

- Displays packages for which newer versions are available.
- Helps identify pending software updates before upgrading.

## 4. Upgrading Installed Packages

Command:

```bash
sudo apt upgrade
```

- Upgrades installed packages to their available newer versions.
- Installs additional dependencies when required.
- Helps keep the system and its software up to date.

## 5. Searching for Packages

Command:

```bash
apt search fastqc
```

- Searches the available package lists for software matching a keyword.
- Can be used to find bioinformatics tools and other software.
- For example, searching for `fastqc` displayed packages such as FastQC, Atropos and Trim Galore.

## 6. Installing Software

Command:

```bash
sudo apt install fastqc
```

- Downloads and installs FastQC.
- Automatically installs the dependencies required by the software.
- FastQC is a bioinformatics tool used for quality control of high-throughput sequencing data.

## 7. Verifying Installed Software

Command:

```bash
fastqc --version
```

Displays the installed FastQC version.

Command:

```bash
apt list --installed | grep fastqc
```

- Lists installed packages and filters the output for FastQC.
- The `grep` command helps locate a specific package in the output.

## 8. Viewing Package Information

Command:

```bash
apt show fastqc
```

Displays detailed information about a package, including:

- Installed and available versions
- Package dependencies
- Package size
- Description and homepage
- Installation status

## 9. Removing Packages and Unused Dependencies

### Removing a package

```bash
sudo apt remove package_name
```

Removes the specified software package while generally retaining its system configuration files.

### Purging a package

```bash
sudo apt purge package_name
```

Removes the package along with its system configuration files.

### Removing unused dependencies

```bash
sudo apt autoremove
```

Removes automatically installed packages that are no longer required by other installed packages.

To simulate the operation without making changes:

```bash
sudo apt autoremove --dry-run
```

The `--dry-run` option allows users to inspect the proposed changes before performing the actual cleanup.

## 10. Applications in Bioinformatics

Package management is particularly useful in bioinformatics because many analysis tools need to be installed and maintained through the command line.

Examples include:

- **FastQC:** Quality control of sequencing reads.
- **BWA:** Alignment of sequencing reads to a reference genome.
- **SAMtools:** Manipulation and analysis of SAM/BAM alignment files.
- **BLAST+:** Sequence similarity searching.

Using APT makes it easier to install software, manage dependencies and maintain a functional computational environment for biological data analysis.
