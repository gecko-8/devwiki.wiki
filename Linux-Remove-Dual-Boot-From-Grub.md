[Up](https://github.com/gecko-8/devwiki/wiki/Linux)

1. In Windows open your terminal as Admin.
1. Run the following command to open Diskpart tool.
    ```diskpart```
1. Enter the following to list the disks  
    ```list disk```
1. Find the disk with the EFI partition (probably Disk 0)
1. Enter the following to select the disk   
    ```select <disk name>```
1. Enter the following to list the partions on the disk  
    ```list partition```
1. Find the EFI partition
1. Enter the following to select the partition  
    ```select <partition name>```
1. Assign the letter Z to the partition
    ```assign letter=z```
1. Exit diskpart with the command
    ```exit```
1. Open File Manager and navigate to the Z: drive.
1. Delete the folder for your Linux install.
1. Open Disk Manager.
1. Delete your Linux partition.
1. Reboot and it should boot directly into Windows.
