# Overview

I will be installing the Plex media server. I am doing this because I have tried to do 5 different other projects and they just did not work. I am going crazy. 

# Lab Steps

1.  mkdir -p ~/plex && cd ~/plex

2. create docker-compose.yml in that directory

3.  add the following to the file, you will need to add your own plex key through this [link](https://account.plex.tv/en/claim), you will also need to configure your own file paths like i did: 

![image](https://github.com/user-attachments/assets/670b54fa-5acf-48ba-bf3a-f01dad3feb32)

4. run `docker compose up -d`

5. plex runs on port 32400 by defualt configure the firewall to run on that port using the follwoing commands:

* sudo ufw allow 32400/tcp

* sudo ufw reload

6. access your plex server through the web with `http://ipaddr:32400/web/`

7. sign into your plex account and add whatever movies and tv you want. 

# Sources

https://github.com/plexinc/pms-docker

https://www.youtube.com/watch?v=xZrdkBJgDp4&embeds_referring_euri=https%3A%2F%2Fwww.perplexity.ai%2F&embeds_referring_origin=https%3A%2F%2Fwww.perplexity.ai&source_ve_path=Mjg2NjY