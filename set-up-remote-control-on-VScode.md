After you finish the last tutorial, you are already good to start running programs on Compute Canada.
But I'd like to introduce VScode to you to make your life easier.
After this tutorial, you can manage and read your files more easily. VScode can make your SSH connection interactive. 
VScode can be used to manage your projects when coding. it supports Python, R, MATLAB and etc.... this platform is designed for programmers.

1. download [VScode](https://code.visualstudio.com/Download)
2. go to **Extensions** and type `ssh`
![image](https://github.com/gan-orlab/tutorials/assets/128440325/4c72ce00-5ec3-409e-82a6-179b839f68a1)
3. install Remote - SSH
4. With the Remote - SSH extension installed, you will see a new Status bar item at the bottom left. The Remote Status bar item can quickly show you in which context VS Code is running (local or remote)

**local**
![image](https://github.com/gan-orlab/tutorials/assets/128440325/d87cebf6-b6be-4cb5-afa9-f08c09c868c4)
**remote**
![image](https://github.com/gan-orlab/tutorials/assets/128440325/bce8056c-e259-49ab-9e52-14b97451bbde)

5. Click on the item (the green icon) will bring up the Remote - SSH commands.
![image](https://github.com/gan-orlab/tutorials/assets/128440325/5c1ce3c1-4c5f-439a-bb71-111b2276a47c)
6. click `connect to Host`
7. click `Configure SSH Hosts...` (I already configure my SSH - Remote and this is why you can see there is a narval.computecanada.ca and a beluga.computecanad.ca)
![image](https://github.com/gan-orlab/tutorials/assets/128440325/564c31c6-1eb9-44e3-b7e3-1ed8492ae9dc)
8. Click the first one (**config** file in your .ssh folder)
![image](https://github.com/gan-orlab/tutorials/assets/128440325/85c0a3cf-3c60-4f54-a99e-eff366c9694a)
9. copy paste the following text to the config file (**change username and username_computecanada to yours first**)


## Mac
Host beluga.computecanada.ca

&nbsp;&nbsp; HostName beluga4.computecanada.ca

&nbsp;&nbsp; IdentityFile /Users/username/.ssh/id_rsa

&nbsp;&nbsp; User username_computecanada

Host narval.computecanada.ca

&nbsp;&nbsp; HostName narval2.computecanada.ca

&nbsp;&nbsp; IdentityFile /Users/username/.ssh/id_rsa

&nbsp;&nbsp; User username_computecanada


## Windows 
Host narval.computecanada.ca

&nbsp;&nbsp; HostName narval.computecanada.ca

&nbsp;&nbsp; IdentityFile ~/.ssh/id_rsa

&nbsp;&nbsp; User username_computecanada


Host beluga.computecanada.ca

&nbsp;&nbsp; HostName beluga.computecanada.ca

&nbsp;&nbsp; IdentityFile ~/.ssh/id_rsa

&nbsp;&nbsp; User username_computecanada


10. save the file and you should be all set!!!
11. SSH on VScode
* click the green icon at the left bottom corner.
![image](https://github.com/gan-orlab/tutorials/assets/128440325/84e5353f-0395-4c88-9ea9-8e49a151c61b)
* you should see both narval.computecanada.ca and beluga.computecanada.ca in the dropped down menu
![image](https://github.com/gan-orlab/tutorials/assets/128440325/d96d5885-2285-470b-aa91-7caa9ce6eff8)

12. if an error window pop out. check the **configure** file and make sure your username is correct, or simply click **retry **
13. another window will be popped out, shown as below. you are now on beluga!!
![image](https://github.com/gan-orlab/tutorials/assets/128440325/19ca2dda-3f9e-4e56-83b7-5f31e4b0962c)

# **SSH - Remote on VScode has the following features**

### open folders and open files
By clicking Open Folder, you will see a drop-down menu, showing a list of files/folders present in your home folder. click the one you wanna open and your working directory will be changed.
**And you can hold your command/control key and click the file/folder to open it**

![image](https://github.com/gan-orlab/tutorials/assets/128440325/5802cca8-2fe8-4bf7-8a91-9ad911548555)


## download files to the local (after you open a folder)
right click the files in the **Explorer** tab

![image](https://github.com/gan-orlab/tutorials/assets/128440325/1bda44ba-bbed-4654-b6a1-a044071a50f4)


**cmd + s or ctrl + s** to save the files!!!

