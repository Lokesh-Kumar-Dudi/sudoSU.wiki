# Creating a Project:  
1. Click `Project` for project menu dropdown.
1. Click `New` from project menu dropdown.
1. A Dialog will Pop-Up that looks like following picture:  
&nbsp;&nbsp;&nbsp;&nbsp;    
![New Project Dialog](https://github.com/Lokesh-Kumar-Dudi/sudoSU/blob/master/wikipics/New_Project.png)  
&nbsp;&nbsp;&nbsp;&nbsp;    
1. Provide a Project name in the provided field.  
1. There are 2 types of Projects that can be created:  
&nbsp;&nbsp;&nbsp;&nbsp;*  Empty Project (to copy SU/SEGY files manually)  
&nbsp;&nbsp;&nbsp;&nbsp;*  SEGY Project  
1. To Create an Empty Project, Select Empty Project CheckButton at the bottom and Click `Next`. You are done.
1. To Create a SEGY Project, Click on the Button below "Choose a SEGY file". Select a SEGY file and Click `Next`.
1. A new Dialog will Pop-Up that looks like following picture:  
&nbsp;&nbsp;&nbsp;&nbsp;    
![New Project Dialog SEGYREAD](https://github.com/Lokesh-Kumar-Dudi/sudoSU/blob/master/wikipics/New_Project_Dialog_SEGYREAD.png)  
&nbsp;&nbsp;&nbsp;&nbsp;  
1. Choose parameters to Convert SEGY file into a SU file using SEGYREAD to be used in the project.
1. Hover the mouse pointer over CheckButton label to get a brief description about the parameter or you can   
Click `Help` Button in the right upper corner to know more about the parameters and their uses.  
Click the `Refresh` Button on the left side of `Help` Button to unselect all parameters.
1. After selecting Parameters Click `Finish`. You are done.
1. You can check the status of `New Project` creation Process by Clicking on _`Messages`_.
1. You should be able to see the newly created project in `Projects` folder in your installation directory.
# 
# Opening a Project:
1. Click `Project` for project menu dropdown.
1. Click `Open` from project menu dropdown.
1. By Default `sudoSU` looks for 'your projects' in `Projects` folder in the installation directory.
1. You can choose a Project from there or any folder having SU files.
1. Default behaviour can be changed by going into `Settings`. It is discussed [here](https://github.com/Lokesh-Kumar-Dudi/sudoSU/wiki/Settings).  
#
# Saving a Project:
1. Click `Project` for project menu dropdown.
1. Click `Save` from project menu dropdown.
1. This saves a time stamped copy of all the commands executed in the current session of opened Project in a file called   
`history.txt` present in your current project's folder.    
1. To Backup History, rename the `hstory.txt` file. To clear History, clear the contents of `history.txt` or delete it.  
#
# Closing a Project:
1. Click `Project` for project menu dropdown.  
1. Click `Close` from project menu dropdown. 
1. If you haven't saved all of your current session's command history a Dialog will Pop up that looks like following picture:  
&nbsp;&nbsp;&nbsp;&nbsp;  
![Closing project dialog](https://github.com/Lokesh-Kumar-Dudi/sudoSU/blob/master/wikipics/Closing_project.png)  
&nbsp;&nbsp;&nbsp;&nbsp;
1. Select 'Close' to discard any changes in command history and close current project.
1. Select 'Save and Close' to save any changes in command history and close the project.   
1. Closing a project will clear the `Staging area, Project Files, Workflows` and `Selected Files` sections in the home screen.  