<!-- # Setting Up Git
note : this documentation is for linux debian 

## 1. Installing Git
    before installing git we need to check if its already installed or not using the command git --version
    it should give you the current git version that you have , if you dont have git on your device you should use this command sudo apt install git to install it , the sudo command is used to execute with another user's privileges (root by default)
    apt is a ackage manager for Debian-based Linux distributions
## 2. Configuring Git
    we will start by git config its a command used to set a configuration variables that control how git looks and operates (it saves your personel identity ect ...)
    git config --global user.name "your name"
    git config --global user.email "your email"
    those tow commands are used to identify associated with your commits by the  name and email (user.name&&email are variables that you modify) , --globay is an option that applys the configuration on the whole os user its focus a specific scope  
## 3. Verification

## 4. Challenges and Solutions

## 5. Lessons Learned -->


# 01 - Setting Up Git

## 1. Installing Git

Before installing Git, check whether it is already installed:

```bash
git --version
```

If Git is not installed, use the following commands on Debian:

```bash
sudo apt update
sudo apt install git
```

- `sudo` executes commands with another user's privileges (root by default).
- `apt` is a package manager used on Debian-based Linux distributions.
- `apt update` refreshes the package lists.
- `apt install git` installs Git.

Run `git --version` again to verify the installation.

## 2. Configuring Git

The `git config` command reads and modifies configuration variables that control how Git looks and operates.

```bash
git config --global user.name "Your Name"
git config --global user.email "Your Email"
```

These commands define the identity associated with commits. The `--global` option applies the configuration to the current operating system user.

Git has three main configuration scopes:

| Scope | Applies to | Priority |
|---|---|---|
| System | All users on the system | Lowest |
| Global | Current OS user | Medium |
| Local | Specific repository | Highest |

## 3. Verification

```bash
git config --list
```

Displays configuration entries from all applicable scopes.

```bash
git config --global --list
```

Displays only global configuration entries.

```bash
git config --list --show-origin
```

Displays configuration entries along with their sources, making it easier to identify conflicting settings.

## 4. Challenges and Solutions

No significant difficulties were encountered during Git installation and configuration.

## 5. Lessons Learned

- Git is a distributed version control system.
- Git configuration controls how Git behaves.
- Local configuration takes precedence over global and system configuration.
- Commit identity is independent of GitHub authentication.
- Git stores commits locally and can operate without an internet connection.
- Internet access is required when communicating with an online remote repository.