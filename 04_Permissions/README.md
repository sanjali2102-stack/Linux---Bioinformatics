# 04 – Linux File Permissions and Ownership

## 1. Understanding Linux Permissions

Linux uses permissions to control who can access, modify or execute files and directories.

### User Categories

| Symbol | Category | Meaning |
|---|---|---|
| `u` | User | Owner of the file |
| `g` | Group | Users belonging to the file's group |
| `o` | Others | All other users |
| `a` | All | Owner, group and others |

### Permission Types

| Symbol | Permission | Meaning |
|---|---|---|
| `r` | Read | View file contents or list directory contents |
| `w` | Write | Modify a file or create/delete directory entries |
| `x` | Execute | Run a file or enter/traverse a directory |

### Understanding Permission Strings

Example:

```text
-rwxr-xr--
```

- First character (`-`) indicates a regular file. Directories begin with `d`.
- `rwx` represents owner permissions.
- `r-x` represents group permissions.
- `r--` represents permissions for others.

## 2. Inspecting Permissions

### Commands Practised

| Command | Function |
|---|---|
| `ls -l filename` | Displays file permissions and ownership |
| `ls -ld directory` | Displays permissions of the directory itself |
| `stat filename` | Displays detailed file information, including ownership and permissions |
| `id` | Displays the current user's UID, GID and group memberships |

### Practical Exercise

Created a file named `sample_data.txt` and inspected its permissions.

```bash
touch sample_data.txt
ls -l sample_data.txt
```

Initially, the file had permissions:

```text
-rw-r--r--
```

This means the owner has read and write permissions, while the group and others have read-only access.

## 3. Changing Permissions – chmod

The `chmod` command modifies file and directory permissions.

### A. Symbolic Method

| Command | Function |
|---|---|
| `chmod u+x sample_data.txt` | Adds execute permission for the owner |
| `chmod u-x sample_data.txt` | Removes execute permission from the owner |
| `chmod g+w sample_data.txt` | Adds write permission for the group |
| `chmod o-r sample_data.txt` | Removes read permission from others |
| `chmod a+x sample_data.txt` | Adds execute permission for everyone |

### Symbols Used

| Symbol | Meaning |
|---|---|
| `+` | Add permission |
| `-` | Remove permission |
| `=` | Set exact permissions |

## 4. Numeric Method of chmod

Each permission is assigned a numerical value.

| Permission | Value |
|---|---:|
| Read (`r`) | 4 |
| Write (`w`) | 2 |
| Execute (`x`) | 1 |

The values are added separately for the owner, group and others.

### Common Permission Settings

| Numeric Mode | Owner | Group | Others |
|---|---|---|---|
| `755` | `rwx` | `r-x` | `r-x` |
| `644` | `rw-` | `r--` | `r--` |

### Commands Practised

```bash
chmod 755 sample_data.txt
chmod 644 sample_data.txt
```

- **755:** Owner gets read, write and execute permissions; group and others get read and execute permissions.
- **644:** Owner gets read and write permissions; group and others get read-only access.

## 5. Understanding Directory Permissions

Directory permissions behave differently from file permissions.

| Permission | Meaning for Directories |
|---|---|
| Read (`r`) | Allows listing directory contents |
| Write (`w`) | Allows creating, deleting and renaming entries, generally together with execute permission |
| Execute (`x`) | Allows entering and traversing the directory |

### Practical Exercise

Created a directory and inspected its permissions.

```bash
mkdir Test_Directory
ls -ld Test_Directory
```

Default permissions observed:

```text
drwxr-xr-x
```

### Testing Directory Permissions

Removed read permission from the owner:

```bash
chmod u-r Test_Directory
```

Restored read permission:

```bash
chmod u+r Test_Directory
```

Removed execute permission:

```bash
chmod u-x Test_Directory
```

Attempted to enter the directory:

```bash
cd Test_Directory
```

The terminal returned:

```text
-bash: cd: Test_Directory: Permission denied
```

Restored execute permission:

```bash
chmod u+x Test_Directory
```

Successfully entered the directory afterwards.

**Observation:** Execute permission is essential for directory traversal. Without it, users cannot enter the directory or access its contents by name.

## 6. File Ownership

Linux associates files and directories with an owner and a group.

In the output of `ls -l`:

```text
-rw-r--r-- 1 vidhi vidhi 0 sample_data.txt
```

- First `vidhi`: File owner.
- Second `vidhi`: Group owner.

### Commands

| Command | Function |
|---|---|
| `chown new_owner filename` | Changes file ownership |
| `stat filename` | Displays detailed ownership information |
| `id` | Displays current user and group information |

**Note:** Changing ownership generally requires administrator privileges (`sudo`) or appropriate ownership rights. The `chown` command was studied, and ownership was inspected without changing the ownership of practice files.

## 7. Creating and Executing a Shell Script

A shell script is a file containing commands that can be executed together.

### Practical Exercise

Created a script named `analysis.sh`:

```bash
#!/bin/bash
echo "Starting bioinformatics analysis..."
echo "Processing sample data..."
echo "Analysis complete!"
```

Made the script executable:

```bash
chmod 755 analysis.sh
```

Executed it:

```bash
./analysis.sh
```

Output:

```text
Starting bioinformatics analysis...
Processing sample data...
Analysis complete!
```

### Relevance to Bioinformatics

File permissions and ownership are important when:

- Running bioinformatics scripts and pipelines.
- Managing access to sequencing datasets.
- Working with shared directories and research groups.
- Protecting files from unauthorised modification.
- Executing analysis workflows in Linux environments.
