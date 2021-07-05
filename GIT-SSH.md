[Up](https://github.com/gecko-8/devwiki/wiki/GIT)

# Create an SSH Key

1. Navigate to your .ssh folder, creating it if necessary. On Windows this should be under `C:\Users\Jason\.ssh`. On MacOS and Linux this will be a hidden folder at `~:/.ssh`.
1. Execute the following command to create the key.
    ```
    ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
    ```
1. When prompted, set a name however you like.
1. When prompted, enter and confirm a passphrase for the key.

# Edit .ssh\config File (if key name other than default)

1. Enter the following into your `.ssh\config` file (following example is for Github)
    ```
    Host github.com
            User git
            Hostname github.com
            PreferredAuthentications publickey
            IdentityFile ~/.ssh/<your key name>
    ```

# Set File Permission (Linux only)

## Fix Permission Handling in WSL (Not needed for general Linux)

1. Edit the ~/etc/wsl.conf
1. Add the following
    ```
    [automount]
    enabled = true
    root = /
    options = "metadata"
    mountFsTab = true
    ```
1. Restart the instance

## Set Permissions

1. Execute the commands
    ```
    chmod 600 <your key name>
    chmod 600 config
    ```

# Start the SSH Agent

## Default ssh-agent Included With Windows 10

1. Open the Windows menu and type "Services"
1. Find the OpenSSH Authentication Agent entry
1. Right-click it and choose Properties
1. Set `Startup Type` to `Automatic`
1. Click Okay

## Linux

Should already be running. You can check with the following command

```
eval "$(ssh-agent -s)"
```

# Register the Key

1. Open your console
1. Navigate to your .ssh folder
1. Enter the following command:
    ```
    ssh-add <Your key name>
    ```
    For example, if your key name is git_rsa, execute (note no extension)
    ```
    ssh-add git_rsa
    ```
1. Enter the passphrase when prompted

# Autostart Agent and Add Key on Login (Linux)

1. Open your ~/.bashrc file.
1. Add the following to the end of it (be sure to replace <your SSH key name> with your key name).
    ```
    # Load identities
    SSH_ENV="$HOME/.ssh/agent-environment"

    function start_agent {
        echo "Initialising new SSH agent..."
        /usr/bin/ssh-agent | sed 's/^echo/#echo/' > "${SSH_ENV}"
        echo succeeded
        chmod 600 "${SSH_ENV}"
        . "${SSH_ENV}" > /dev/null
        /usr/bin/ssh-add ~/.ssh/<your SSH key name>;
    }

    # Source SSH settings, if applicable

    if [ -f "${SSH_ENV}" ]; then
        . "${SSH_ENV}" > /dev/null
        #ps ${SSH_AGENT_PID} doesn't work under cywgin
        ps -ef | grep ${SSH_AGENT_PID} | grep ssh-agent$ > /dev/null || {
            start_agent;
        }
    else
        start_agent;
    fi
    ```
    Source: [https://stackoverflow.com/questions/18880024/start-ssh-agent-on-login](https://stackoverflow.com/questions/18880024/start-ssh-agent-on-login)
1. Restart the instance

# Register the Key on Your GIT Provider

## Github

1. Open the Github console
1. Open your account settings
1. Click `SSH and GPG keys`
1. Under `SSH keys` click New SSH Key
1. Enter a name
1. In the Key field, copy and paste the contents of your <Your key name>.pub file found in your .ssh folder.

## Gitlab

1. Open the Gitlab console
1. Open your account settings
1. Click `SSH Keys`
1. In the Key field, copy and paste the contents of your <Your key name>.pub file found in your .ssh folder.
1. Enter a Title in the title field.
1. You can leave the Expires At field empty.
1. Click Add Key

## AWS CodeCommit

1. Sign-in to the AWS console with your user login (don't use the root account for this).
1. Navigate to the IAM page.
1. Click on Users in the left-hand menu.
1. Click on your user entry.
1. Select the Security Credentials tab.
1. Under SSH Keys for AWS CodeCommit click Upload SSH Public Key.
1. Copy and paste the contents of your <Your key name>.pub file found in your .ssh folder.
1. Click the Upload SSH Public Key button.
