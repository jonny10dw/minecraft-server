# Install Minecraft on Linux (Ubuntu)

> A quick reference for deploying a Minecraft server on Linux (Ubunutu 26.04 LTS)

---

## External links:
  * https://www.minecraft.net/en-us/download/server
  * https://minecraft.wiki/w/Server.properties

## Commands to run step by step

```console
# # update current system software:
# apt update && apt upgrade -y

# # install the java development kit:
# apt install -y openjdk-25-jdk

# # create a minecraft service account:
# useradd -r -M -U -d /nonexistent -s /usr/sbin/nologin minecraft-runner

# #configure the firewall
# ufw allow 25565/tcp

# # enable the firewall
# ufw enable

# # double check out new rule is added
# ufw status

# # create minecraft server directory
# mkdir /opt/minecraft-server

# # move to the new directory
# cd /opt/minecraft-server

# # download the minecraft server
# curl -L https://piston-data.mojang.com/v1/objects/33680f5f2ac32864d6d7cf5e56a705fdb3e05f4c/server.jar -o minecraft_server.26.3.jar

# # start the server, to populate all the files
# java -Xmx4G -Xms4G -jar minecraft_server.26.3.jar nogui

# # accept the license agreement
# nano eula.txt

 * set to true, save and exit
 * cntrl + x and then yes

# # start the server one more time
java -Xmx4G -Xms4G -jar minecraft_server.26.3.jar nogui

# # set your user in game as an operator
# op <username>

# # stop the server 
  * cntrl + c

# # make the minecraft-runner user the owner of the directory
# chown -R minecraft-runner:minecraft-runner /opt/minecraft-server

# # set up systemd service file so the server starts automatically, create the file"
# nano /etc/systemd/system/minecraft.service

# # reload the systemd daemon (background process), so it picks up the new file we created
# systemctl daemon-reload

# # enable the new systemd service we created, so it will automatically start if the server is rebooted
# systemctl enable minecraft.service

# # reboot the server so all the updates we made earlier take effect
# reboot

# # next, test the game client 
```
