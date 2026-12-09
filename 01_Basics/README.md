# 01 - Linux Basics and Navigation

## 1. Introduction to Linux

Linux is an open-source operating system widely used in scientific computing, programming and bioinformatics.

It provides a command-line environment that allows users to manage files, directories, software and computational workflows.

## 2. Understanding the Linux Terminal

- Terminal: An interface used to interact with the operating system through text commands.
- Shell: A program that interprets commands entered by the user.
- Bash: Bourne Again Shell, a commonly used Linux shell.

## 3. Basic Linux Commands

| Command | Function |
|---|---|
| `pwd` | Displays the present working directory. |
| `ls` | Lists files and directories. |
| `ls -l` | Displays a detailed directory listing. |
| `ls -a` | Displays hidden files and directories. |
| `ls -la` | Displays all files, including hidden ones, in detailed format. |
| `whoami` | Displays the current username. |
| `date` | Displays the system date and time. |

## 4. Understanding Command Outputs

### pwd
Displays the absolute path of the current working directory.

Example:
`/home/Sanjali/Linux---Bioinformatics`

### ls
Displays visible files and directories in the current location.

### ls -l
Displays additional information such as:
- File permissions
- Number of hard links
- Owner and group
- File size
- Last modification date and time

### ls -a
Displays hidden files and directories as well.

In Linux, names beginning with a dot (.) are conventionally hidden.

### whoami
Displays the username of the currently logged-in user.

### date
Displays the system's current date and time.

## 5. Practical Observations

- The current Linux user in this environment is `vidhi`.
- The project directory is `/home/vidhi/linux-for-bioinformatics`.
- The `.git` directory is hidden and contains Git repository information.
- The `ls` command displays directory contents in a compact format, whereas `ls -l` provides additional file information.

## 6. Relevance to Bioinformatics

Basic Linux navigation is essential for bioinformatics because computational analyses frequently involve navigating directories containing sequencing data, reference genomes, annotation files and analysis outputs.

Commands such as `pwd`, `ls` and `ls -l` help users locate datasets, inspect directory structures and understand file organisation before beginning an analysis.

## 7. Commands Practised

- [x] pwd
- [x] ls
- [x] ls -l
- [x] ls -a
- [x] ls -la
- [x] whoami
- [x] date

## 8. Directory Navigation in Linux

Linux provides the `cd` (change directory) command to move between directories.

### Important Navigation Commands

| Command | Function |
|---|---|
| `cd directory_name` | Enters the specified directory. |
| `cd ..` | Moves to the parent directory. |
| `cd ~` | Moves to the user's home directory. |
| `cd /path/to/directory` | Navigates using an absolute path. |
| `pwd` | Displays the current working directory. |
| `cd -` | Switches to the previous working directory. |
### Absolute and Relative Paths

*Absolute Path:*
- Specifies the complete location of a file or directory starting from the root directory (/).
- Example: `/home/Sanjali/Linux---Bioinformatics/01_Basics`

*Relative Path:*
- Specifies a location in relation to the current working directory.
- Example: `01_Basics`, when the current directory is `/home/Sanjali/Linux---Bioinformatics.`

### Special Directory Symbols

| Symbol | Meaning |
|---|---|
| `/` | Root directory |
| `~` | Home directory |
| `.` | Current directory |
| `..` | Parent directory |

### Practical Exercise

The following commands were executed successfully:

```bash
cd 01_Basics
pwd
cd ..
pwd
cd ~
cd ~/Linux---Bioinformatics
cd -
```
### Relevance to Bioinformatics

Directory navigation is important when working with large bioinformatics projects containing raw sequencing data, reference genomes, annotation files and analysis results.

Understanding absolute and relative paths helps users locate datasets, organise project directories and execute analysis scripts from the correct locations.
## 9. Tab Completion and Command History

### Tab Completion

Tab completion is a feature that automatically completes commands, filenames and directory names when the Tab key is pressed.

*Example:*

```bash
cd 01_B
```

Pressing Tab completes the directory name to 01_Basics when the match is unambiguous.

*Advantages:*
- Reduces typing effort.
- Minimises spelling errors.
- Makes command-line navigation faster.

### Command History

Linux Bash maintains a history of previously executed commands.

| Command / Shortcut | Function |
|---|---|
| `history` | Displays previously executed commands with their numbers. |
| `↑` | Recalls the previous command. |
| `↓` | Moves forward through command history. |
| `Ctrl + R` | Searches previously executed commands interactively. |
| `Esc` | Exits the interactive history search without executing the selected command. |

### Practical Exercise

The following operations were practised:

- Used Tab completion to complete a directory name.
- Used `history` to view previously executed commands.
- Used the Up and Down arrow keys to navigate command history.
- Used `Ctrl + R` to search for a previous command containing `nano`.
- Pressed `Esc` to exit the search.

### Relevance to Bioinformatics

Tab completion helps when navigating directories containing long sample names, sequencing files and reference datasets.

Command history helps users recall previously executed analysis commands, reducing repetitive typing and making workflows easier to reproduce.
