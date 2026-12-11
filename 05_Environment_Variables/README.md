# Section 5: Environment Variables

## 1. Introduction to Environment Variables

Environment variables are named values used by the operating system and programs to store configuration information.

They help programs access information such as usernames, home directories, executable locations and software settings.

## 2. Viewing Environment Variables

Linux provides several commands to view environment variables.

| Command | Function |
|---|---|
| `echo $USER` | Displays the current username |
| `echo $HOME` | Displays the home directory |
| `echo $PATH` | Displays executable search directories |
| `printenv` | Displays environment variables |
| `printenv USER` | Displays a specific environment variable |
| `env` | Displays the current process environment |
| `which ls` | Locates the executable for `ls` |

To display the value of a variable, the `$` symbol is used before its name.

```bash
echo $USER
echo $HOME
echo $PATH
```

To view all environment variables:

```bash
printenv
```

To view a specific variable:

```bash
printenv USER
printenv HOME
```

## 3. Creating Shell Variables

A shell variable can be created by assigning a value to a variable name.

```bash
GENE_NAME=TP53
```

To display its value:

```bash
echo $GENE_NAME
```

Shell variables are initially available only within the current shell session.

## 4. Exporting Variables

The `export` command converts a shell variable into an environment variable, making it available to child processes.

First, create a shell variable:

```bash
GENE_NAME=TP53
```

Export the variable:

```bash
export GENE_NAME
```

To verify that the variable has been exported:

```bash
export -p | grep GENE_NAME
```

The output displays the exported variable.

## 5. Environment Variables and Child Processes

When a new process is created, it can inherit environment variables from its parent process.

For example:

```bash
bash -c 'echo $GENE_NAME'
```

If `GENE_NAME` has been exported, the child Bash process can access its value.

A variable that has not been exported is not automatically available to child processes.

## 6. Temporary Environment Variables

The `env` command can provide a variable to a specific command without permanently changing the existing shell variable.

For example:

```bash
env GENE_NAME=BRCA1 bash -c 'echo $GENE_NAME'
```

This creates a temporary environment variable for the child process.

The original variable in the parent shell remains unchanged.

## 7. Understanding the PATH Variable

`PATH` is an environment variable containing a list of directories in which Linux searches for executable programs.

When a command is entered in the terminal, Linux searches these directories to locate the corresponding executable.

To display the PATH variable:

```bash
echo $PATH
```

The directories are separated by colons (`:`).

To display each directory separately:

```bash
echo $PATH | tr ':' '\n'
```

To locate an executable:

```bash
which ls
```

This displays the location of the `ls` executable.

## 8. Modifying the PATH Variable

A new directory can be temporarily added to PATH using the `export` command.

First, create a directory for personal bioinformatics tools:

```bash
mkdir -p ~/my_bioinformatics_tools
```

Add this directory to PATH:

```bash
export PATH="$PATH:$HOME/my_bioinformatics_tools"
```

The new directory is now included in the executable search path.

This allows scripts stored inside the directory to be executed by their names without specifying their complete file paths.

## 9. Making PATH Changes Permanent Using .bashrc

Changes made to PATH using `export` are temporary and generally last only for the current shell session.

To make the change permanent, the `.bashrc` configuration file can be edited.

Open the file:

```bash
nano ~/.bashrc
```

Add the following lines at the end:

```bash
# Add personal bioinformatics tools to PATH
export PATH="$PATH:$HOME/my_bioinformatics_tools"
```

Save the file and apply the changes:

```bash
source ~/.bashrc
```

The custom directory will now be added to PATH automatically whenever a new interactive Bash session starts.

## 10. Creating and Executing a Bash Script

A Bash script is a file containing commands that can be executed together.

A sample script was created inside the personal bioinformatics tools directory.

Create the file:

```bash
nano ~/my_bioinformatics_tools/hello_bio.sh
```

Add the following content:

```bash
#!/bin/bash
echo "Hello! My bioinformatics environment is working."
```

The first line specifies the Bash interpreter.

Save the file and provide execution permission:

```bash
chmod +x ~/my_bioinformatics_tools/hello_bio.sh
```

Since the directory has already been added to PATH, the script can be executed using:

```bash
hello_bio.sh
```

## 11. Removing Environment Variables

The `unset` command removes a variable from the current shell.

```bash
unset GENE_NAME
```

To check its value:

```bash
echo $GENE_NAME
```

The output will be blank because the variable no longer exists.

An empty variable can also be created:

```bash
GENE_NAME=""
```

It is important to distinguish between an unset variable and an empty variable:

- **Unset variable:** The variable does not exist.
- **Empty variable:** The variable exists but contains no value.

An empty variable can also be exported:

```bash
export GENE_NAME
```

## 12. Practical Applications in Bioinformatics

Environment variables are useful in bioinformatics and computational biology for:

- Configuring executable paths for bioinformatics tools.
- Storing reference genome and database locations.
- Managing sample identifiers and analysis settings.
- Making software accessible from different working directories.
- Configuring reproducible analysis environments.
- Setting up the working environment for computational pipelines.
