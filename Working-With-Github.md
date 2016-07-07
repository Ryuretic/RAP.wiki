# Github Procedure

1. Log into Github and create a repository.

2. Log into your VM and create the files you want to add. For this project, the SDN Hub OVA was used to create the VM. Mininet-WiFI was then installed (Thank you very much Ramon Fontes!). Files were saved in the below directories. 

3. Perform the following commands: 

    git init  
    git remote add origin https://github.com/Ryuretic/RAP.git  
    git add --all mininet-wifi/Ryuretic/    
    git add --all ryu/ryu/app/Ryuretic/    
    git commit -m "Initial File Commit"    
    git pull origin master  (be prepared to save and exit in VI)    
    git push origin master    

Files should now be saved to the repo  
    