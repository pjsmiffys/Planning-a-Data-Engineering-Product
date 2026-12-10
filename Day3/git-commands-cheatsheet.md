git-commands-cheatsheet.md

## Option A- Cloneing a repo via a secure ssh-link

1. On git-bash, type in ```ssh-keygen```
2. Navigate to .ssh using cd.
3. Use cat to copy the id_XXXXXX.pub file contents.
***Go onto GitHub Web***
4. In the GLOBAL settings page, under "SSH & GPG Keys", add your copied content from step 3. 
5. Copy the repo's ssh url. 
6. In GitBash, run ```git clone URL``` where you want to clone it. 

Note: Now, any time the VM accesses a private repo or an ssh url, it will be authenticated correctly.

## Option B - Cloning a public repo using HTTPS

1. Go onto the public repo on GitHub.
2. Copy the HTTPS link. 
3. In gitbash, navigate to the folder where you want to clone the repo.
4. In gitbash, run ```git clone URL```.

## Making changes and updating the repository.

1. Any changes you make, are done locally. 
2. To update the repo, you must do the following:
3A. ```git add <filenamne> <filename2>```
3B. ```git commit -m "MUST HAVE A MESSAGE HERE"```
3C. ```git push```

Note: If using a HTTPS url, you might get a pop up asking you to sign in on the web. 
Note 2: When trying to commit for the first time, GitHub might ask you to run two commands to identify yourself. 
