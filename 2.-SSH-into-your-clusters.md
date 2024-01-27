**SSH (Secure Shell)** connects your computer to another computer (Compute Canada in this case).
Clusters of Compute Canada are all using Linux opearting system. So you have to run your jobs by entering commands (yes, I know it is annoying)


## Windows
1. create your SSH key
* Click Start, type **PowerShell**, and then click Windows PowerShell.
* type `ssh-keygen -t rsa` in the window

![image](https://github.com/gan-orlab/tutorials/assets/128440325/59b5a52f-4c74-465f-8723-aadba1c9dea3)

* press enter
* by default, the file will be stored in C:\Users\mobiu/.ssh/ (**mobiu is my username and .ssh is a hidden folder**)
* it asks your to enter passphrase for your SSH _Enter passphrase (empty for no passphrase):_
* leave it empty and press enter (I will explain)
* press enter again 

2. access your SSH public key
* go to C:\Users\username/.ssh/ (change username to yours). you can simply open your C disk and go to Users and then click your username. (**make sure you make your hidden files visible**).
* find **id_rsa.pub** and open it with your text editor
* copy all the text and log in to your [compute canada account](https://ccdb.alliancecan.ca/)
* go to **My Account >> Manage SSH Keys**
* paste the text (your public key) to **SSH Key**
* click "Add key"

3. SSH to a cluster
* on your Powershell, type `ssh -l username_computecanada beluga.computecanada.ca` (your username_computecanada can be found in **Home** on Compute Canada website). and you can do `ssh -l username_computecanada narval.computecanada.ca` if you wanna SSH to another cluster(narval is another cluster on compute canada)
for example: `ssh -l liulang beluga.computecanada.ca`
![image](https://github.com/gan-orlab/tutorials/assets/128440325/df5c7a8b-54be-44ed-b696-0c1a6a767bc9)

4. set up your home folder 
* type `cp -a ~dionnela/documents/default_environment/.[a-z]* ~/projects/def-grouleau/COMMON/* ~/` after you SSH to compute canada


## Mac 
1. create your SSH key
* go to Launchpad and type **terminal**, and then click terminal
* type `ssh-keygen -t rsa` in the window
![image](https://github.com/gan-orlab/tutorials/assets/128440325/36dc6100-cdfc-48c7-91bd-f6e40bf29782)
* press enter
* by default, the file will be stored in /Users/lang/.ssh (**lang is my username and .ssh is a hidden folder**)
* it asks your to enter passphrase for your SSH _Enter passphrase (empty for no passphrase):_
* leave it empty and press enter (I will explain)
* press enter again 

2. access your SSH public key
* go to /Users/username/.ssh (change username to yours). you can simply open your Finder and go to your User folder, shown below  (**make sure you make your hidden files visible**).)
![image](https://github.com/gan-orlab/tutorials/assets/128440325/fd0c44b6-a4dd-4113-902c-12d1f40e59ed)
 
* find **id_rsa.pub** and open it with your text editor
* copy all the text and log in to your [compute canada account](https://ccdb.alliancecan.ca/)
* go to **My Account >> Manage SSH Keys**
* paste the text (your public key) to **SSH Key**
* click "Add key"

3. SSH to a cluster
* on your terminal, type `ssh -l username_computecanada beluga.computecanada.ca` (your username_computecanada can be found in **Home** on Compute Canada website). and you can do `ssh -l username_computecanada narval.computecanada.ca` if you wanna SSH to another cluster(narval is another cluster on compute canada)
for example: `ssh -l liulang beluga.computecanada.ca`

![image](https://github.com/gan-orlab/tutorials/assets/128440325/993c245d-bbd9-420d-95a8-047d02938747)


4. set up your home folder 
* type `cp -a ~dionnela/documents/default_environment/.[a-z]* ~/projects/def-grouleau/COMMON/* ~/` after you SSH to compute canada

