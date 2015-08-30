#### Prerequisites
- root access on a PC running Linux with read/write access to the Kerio Connect store directory

#### Steps
1. Install **swatch** (if necessary). On Debian/Ubuntu: `apt-get install swatch`
2. Save the **.swatchrc** file into /root
3. Make the directory for the script file: `mkdir /opt/senderblock`
4. Save the **senderblock.bash** file into **/opt/senderblock**
5. `chmod +x /opt/senderblock/senderblock.bash`
6. If you're not on the Kerio Connect server (or if the store directory has been moved), edit the `STOREDIR` variable in the **senderblock.bash** file.
7. (optional) edit the `RULENAME` and `LOGFILE` variables in the **senderblock.bash** file. 
7. Start the swatch process with the following parameters:  
`--tail-file`: the full path to **spam.log**  
`--daemon` (optional): run in the background  
example: `swatch --tail-file=/opt/kerio/mailserver/store/logs/spam.log --daemon`