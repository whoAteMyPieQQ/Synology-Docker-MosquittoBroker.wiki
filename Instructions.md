### Installing Eclipse Mosquitto in Synology Docker - Basic installation.

> Log into Synology. Go into File Station.

> Under [docker] root folder. Create a new folder called [mosquitto-demo].

<p align="center" width="100%"><img width="70%" src="https://github.com/whoAteMyPieQQ/Synology-Docker-MosquittoBroker/assets/135483065/65f90328-3bfe-4b38-a0da-e768b6045b32"></p>

> Under [mosquitto-demo] folder, create two new folders, [config] and [log]

<p align="center" width="100%"><img width="70%" src="https://github.com/whoAteMyPieQQ/Synology-Docker-MosquittoBroker/assets/135483065/5426ca63-8316-414b-bd1f-6a7005518a77"></p>


> Your directory should mimic the following

Docker/mosquitto-demo
Docker/mosquitto-demo/config
Docker/mosquitto-demo/log

> FYI, the folder names are for demo purposes, you are welcome to name these folders to anything you like.

> Go to https://github.com/whoAteMyPieQQ/Synology-Docker-MosquittoBroker and download [mosquitto.conf] and [mosquitto.log]


<p align="center" width="100%"><img width="70%" src="https://github.com/whoAteMyPieQQ/Synology-Docker-MosquittoBroker/assets/135483065/1393bfea-a688-4b5c-8e6d-7ff17ca4332c"></p>

> Upload [mosquitto.conf] into [Docker/mosquitto-demo/config] folder.

As you can see the conf file contain the bare essential configurations.

<p align="center" width="100%"><img width="70%" src="https://github.com/whoAteMyPieQQ/Synology-Docker-MosquittoBroker/assets/135483065/9e49b219-a24c-4646-8718-2ae43c384654"></p>

> Upload [mosquitto.log] into [Docker/mosquitto-demo/log] folder.

As you can see the log file is empty, fresh.

<p align="center" width="100%"><img width="70%" src="https://github.com/whoAteMyPieQQ/Synology-Docker-MosquittoBroker/assets/135483065/d579c7f5-edba-482c-b63f-f7fda940998c"></p>


** File and folder structure are done. We will now move onto setting up the Mosquitto server in Docker.

> Open Docker. Go to Registry, search for [mosquitto].

> Select [eclipse-mosquitto] and download this image.

<p align="center" width="100%"><img width="70%" src="https://github.com/whoAteMyPieQQ/Synology-Docker-MosquittoBroker/assets/135483065/bd97bcdc-34cb-47df-9cd9-879ccfee5d1a"></p>

>  When prompted for the version, you can use [latest] for simplicity or choose one of the latest non open ssl verion. 

<p align="center" width="100%"><img width="70%" src="https://github.com/whoAteMyPieQQ/Synology-Docker-MosquittoBroker/assets/135483065/6a666afd-bd23-4a41-8488-630e09e3c187"></p>

>  Download this image and go into [Image] tab and await for download completion.

>  In [Image] tab, find the [eclipse-mosquitto], then click [Launch]

<p align="center" width="100%"><img width="70%" src="https://github.com/whoAteMyPieQQ/Synology-Docker-MosquittoBroker/assets/135483065/5accfaf2-b03d-4a70-9b10-6659492721c4"></p>


> When prompted for Network setup, choose [Use the same network as Docker Host]. Click Next. 

<p align="center" width="100%"><img width="70%" src="https://github.com/whoAteMyPieQQ/Synology-Docker-MosquittoBroker/assets/135483065/5ac60569-2426-4859-8b02-db43643f34c5"></p>


	FYI, mosquitto default port is 1883.

> Change [Container Name] to your preference. For this demo, we will call it [mosquitto-demo].

<p align="center" width="100%"><img width="70%" src="https://github.com/whoAteMyPieQQ/Synology-Docker-MosquittoBroker/assets/135483065/c031640c-e7f5-4954-8d8b-d16a3d734b8e"></p>


> Some people prefer checking [Enable auto-restart]. Enable this based on your preference. I will leave it off. As I would want to know if mosquitto server crashes. 

> Go into [Advanced Settings], under [Environment] tab. Add a new variable and the following value

Variable: TZ
Value: Pacific/Auckland

Find your city's TZ using wiki
https://en.wikipedia.org/wiki/List_of_tz_database_time_zones#AUCKLAND

<p align="center" width="100%"><img width="70%" src="https://github.com/whoAteMyPieQQ/Synology-Docker-MosquittoBroker/assets/135483065/04012e54-4a04-45da-bfb2-d6f243a79a55"></p>

> Click Save

> Back in [General Settings], click Next

> Add a new folder 

	Folder: docker/mosquitto-demo/config

	Mount path: /mosquitto/config

> Add a new file

	File: docker/mosquitto-demo/log/mosquitto.log

	Mount path: /mosquitto/log/mosquitto.log


<p align="center" width="100%"><img width="70%" src="https://github.com/whoAteMyPieQQ/Synology-Docker-MosquittoBroker/assets/135483065/ce97d508-e7da-4895-8f18-145e953fc1d7"></p>

FYI, the mount path is preset in mosquitto, thus needs to be exactly this.

> Click Next.

> Check if you want the instance to run immediately. Click Done.

> Back in Docker. Go into Contianer tab. Check if your mosquitto-demo instance is running. 

> Select your mosquitto-demo instance and click Details.

> Check the [Log] tab, it should be empty.

> Using Windows Explorer, navigate to your Synology nas. 

> Get into Docker > mosquitto-demo > log > mosquitto.log

By default Docker folder isnt shared on the network. You may need to share the folder if you wish to do this validation. Not compulsory.

Look through the log. A clean correct log should look like something below.

	mosquitto version 2.0.9 starting
	Config loaded from /mosquitto/config/mosquitto.conf.
	Opening ipv4 listen socket on port 1883.
	Opening ipv6 listen socket on port 1883.
	mosquitto version 2.0.9 running

If see an entry with the following [Starting in local only mode. Connections will only be possible from clients running on this machine]. This mean the instance have not read the conf file correctly. Double check the mounting path or ensure the conf file exist. 

> Google [MQTTX]. Go on there main page and download their desktop client app. Install and run the app.

We will simulate messages being sent between two devices using our mosquitto server on Synology.

> In MQTTX, click on New Connection. Create a new device with the following info.

Name: Device1
Host: 10.1.8.3 (protocol can remain as mqtt://)

> Click Connect

> Create another device by clicking on the [+] button.

Name: Device2
Host: 10.1.8.3 (protocol can remain as mqtt://)

> Click Connect

> Under Device2, add New Subscription.

Topic: SteaknChesePies

32. Click Confirm

33. Go back to Device1. 

34. Create a message with the following info.

Topic: SteaknChesePies
Message: FreePieCoupon!
Payload type: Plaintext

35. And send!

36. Now check Device2, it should now have received the latest topic and the associated message! 





