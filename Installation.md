### Follow the steps described below to Install sudoSU.

***
1. Clone the source code using **git** or Download the zip folder from the [Repository](https://github.com/Lokesh-Kumar-Dudi/sudoSU).  
2. Open a terminal in the directory where your source code is and execute the following command.  
`bash install.sh`
3. The Default installation directory is `~/sudoSU`. You can provide the full path of any directory you want your installation directory to be.   
4. Execute the following command in the terminal after the installation is complete.  
`gedit ~/.bashrc`
5. This should open `.bashrc` file from your home directory in a text editor.
6. Now add the following line at the last line of your `.bashrc` file.  
`export PATH=$PATH:~/bin`   
This will let the terminal know where to look for `sudoSU` command. 
7. Now Execute the following command in the terminal.  
`source ~/.bashrc`  
This will apply the changes done to `.bashrc`.
8. Now your system knows What to do when you want to run **sudoSU**.
9. Steps 4-8 are required to make `sudoSU` command to run the GUI from a terminal.

***
Installation is complete now. 
