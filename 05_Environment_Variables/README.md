# 05 - Environment Variables

## 1. Understanding Environment Variables

Environment variables are named values used by the operating system and programs to store configuration information.

They help programs access information such as usernames, home directories, executable locations and software settings.

## 2. Viewing Environment Variables

| Command | Function |
|---|---|
| `echo $USER` | Displays the current username |
| `echo $HOME` | Displays the home directory |
| `echo $PATH` | Displays executable search directories |
| `printenv` | Displays environment variables |
| `printenv USER` | Displays a specific environment variable |
| `env` | Displays the current process environment |
| `which ls` | Locates the executable for ls |

## 3. Creating Shell Variables

A shell variable can be created using:

```bash
GENE_NAME=TP53
