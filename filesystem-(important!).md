As I mentioned previously, we are sharing a sponsors with other labs. so the **permanent storage** is limited.

[reference](https://docs.alliancecan.ca/wiki/Storage_and_file_management) for this documentation

On compute canada (any cluster), the filesystem can be classified into the following types:
HOME: 50G large. use it to store your env files. **Permanent storage**

PROJECT: there is a quota. be careful when you are transferring files into it. we use to share data and script in the lab. **Permanent storage**

SCRATCH: 20T large. use it for your computational process. **it is not for storage!!** Files older than 60 days are purged!!!! A reminder email will be sent to you and notify you when there are files older than 60 days. 


the quota can be visualized by the command `diskusage_report` (I have multiple accounts on compute canada so your output will be different from the example below)

![image](https://github.com/gan-orlab/tutorials/assets/128440325/cc9811a3-99e9-4b74-9670-095a045bb6c6)


when you wanna view the size of your folder/files

use `ls -lt` or `du -sh [folder]`
