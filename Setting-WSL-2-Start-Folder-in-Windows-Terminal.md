[Up](https://github.com/gecko-8/devwiki/wiki/WSL-2)  

These steps will show you how to set your WSL 2 start location to the home directory (~) but can be adjusted for any location.

1. Open your WSL 2 shell.
1. Type the following command to go to your home directory.
    ```
    cd ~
    ```
1. Type the following command to get the path of your home folder:
    ```
    pwd
    ```
1. Open Windows Terminal and open Settings.
1. In your WSL 2 settings under profiles/list, find the WSL 2 profile.
1. Note the name of the profile (e.g. Ubuntu-20.04).
1. Add a line in the profile like this:
    ```
    "startingDirectory": "//wsl$/<profile name>/home/<your username>"
    ```
1. Save the settings and restart Windows Terminal. You're WSL 2 should now open at the ~ folder.