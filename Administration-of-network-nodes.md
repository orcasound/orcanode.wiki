# Overview

As of mid-2024, Orcasound nodes are mostly deployed as Raspberry Pi computers with the Pisound HAT. The swarm is managed by cloning a working SD card and modifying the .env file to update the node name and other metadata. Remote access is accomplished via [Dataplicity](https://www.dataplicity.com/app/).

A goal for 2024 is to investigate swarm management tools like Balena and Nerves, and ultimately migrate to one of them (from Dataplicity) at the same time we release a new version of the `orcanode` code base.

# Network administration

This section includes step-by-step guides to adding a hydrophone node (live audio "feed") to the Orcasound network, adjusting them once they are functional, and remotely investigating their performance.

## Set up a new node in the Orcasound hydrophone network

1. Procure and set up all the [recommended Orcasound hardware and software](https://github.com/orcasound/orcanode/wiki/Current-hardware-software-solution#current-orcasound-solution-or-live-ocean-listening), including a high-endurance SD card with the `orcanode` software installed.
2. Power up the node computer, e.g., by attaching it via a live Power Over Ethernet (POE) cable, or by plugging it into a USB-C power adapter if WiFi will be used for connectivity.
3. Use a pair of headphones to monitor the live audio signal (via the output jack on the Pisound DAC HAT) and do a "tap test" on the hydrophone(s) to ensure there is a mono or stereo signal and that the software is running locally (with LOOPBACK enabled).
4. Follow the [general Orcasound trouble-shooting procedures](https://github.com/orcasound/orcanode/wiki/Administration-of-network-nodes#general-trouble-shooting-strategies-for-orcasound-nodes) to be sure the Internet connection is working and the audio data are streaming to cloud-based storage.
5. If you are deploying two hydrophones for stereo sound, [build a binaural stand](https://github.com/orcasound/orcanode/wiki/Binaural-Stand).
6. Deploy the hydrophone(s)!
7. Do a "rock test" to ensure the hydrophone is still working and to measure end-to-end latency of the streaming system.
8. Add the new node to the feed table for the live-listening web app via the `Create` button within the [orcasite admin UI](https://live.orcasound.net/admin?api=Radio&resource=Feed&table=&action_type=read&action=read). If you don't yet have an admin account, first [register](https://live.orcasound.net/register) and then request upgrade to administrator role via email to admin@orcasound.net ...
9. Update the new feed page for the location with deployment details and a site photo.
10. [Create a static map of the hydrophone location](https://github.com/orcasound/orcanode/wiki/Generating-a-static-map-image).
11. [Add the new node to the OrcaHello AI pipeline](https://github.com/orcasound/aifororcas-livesystem/tree/main/InferenceSystem#adding-a-new-hydrophone), where the {namespace} should be the slug value configured for the Orcasite feed.
12. Add a [Mezmo view](https://app.mezmo.com/313dbd82f3/logs/view) for viewing the logs.  One way to do this is by going to the [Orcanode Monitor dashboard](https://orcanodemonitor2.azurewebsites.net/), clicking on the Mezmo cell for the node that says "NoView" to bring up a view for that node, and then clicking Save.

## Adjust settings on a remote node

### Change configuration via environment variables

1. Login to [Dataplicity](https://www.dataplicity.com/app/) using the shared administrative password
2. Select the node of interest
3. Change to the `pi` user with this command: `su pi`
4. Enter the `pi` user password for that node
5. As user `pi` change to the home directory: `/home/pi` with the command `cd ~` or `cd /home/pi`
6. Change to the `orcanode` directory that holds the Orcasound streaming code (`~/orcanode` or `~/orcanode/node`)
7. Edit the `.env` file (e.g. with `vi` or `nano`) with reference to the [orcanode .env file setup guidance](https://github.com/orcasound/orcanode/wiki/Current-hardware-software-solution#finish-by-setting-environmental-variables--remote-access-software)
8. If you want new settings to take effect immediately (as opposed to upon the next scheduled container restart), try these commands:

`docker-compose down`

and (after ~15 seconds for the Docker container to stop) then

`docker-compose up -d`

to restart the container.

### Adjust cron jobs for container restarts

Pending a re-write of the orcanode code, we use a cronjob to recover from an extended power loss and prevent the streaming audio manifest file from getting too large. Here is the current method for editing the cron jobs (assuming you've gained remote access via e.g. Dataplicity and are user `pi`):

1. Execute `sudo crontab -e` to edit the root user cron job table.
2. Edit the last couple lines of the crontab (see example below). The default editor is Vi, so to save any changes and close the editor, use the command `ZZ`

**Crontab jobs (last updated 9/18/2024):**
```
# m h  dom mon dow   command
0 0 * * * /usr/local/bin/docker-compose -f /home/pi/orcanode/node/docker-compose.yml down && /usr/local/bin/docker-compose -f /home/pi/orcanode/node/docker-compose.yml up -d
@reboot sleep 60 && /usr/local/bin/docker-compose -f /home/pi/orcanode/node/docker-compose.yml down && /usr/local/bin/docker-compose -f /home/pi/orcanode/node/docker-compose.yml up -d
```

It may also be worth checking the local crontab for user `pi` by executing `crontab -e` and using the default Pico editor to comment out or delete any jobs so that the crontab takes no actions regarding the Docker container(s).


## Access a running container on a remote node

1. Login to [Dataplicity](https://www.dataplicity.com/app/) using the shared administrative password
2. Select the node of interest
3. Change to the `pi` user with this command: `su pi`
4. Enter the `pi` user password for that node
5. As user `pi` change to the home directory: `/home/pi` with the command `cd ~` or `cd /home/pi`
6. Change to the `orcanode` directory that holds the Orcasound streaming code (`~/orcanode` or `~/orcanode/node`)
7. Use command `docker ps` to find the name of the running streaming container
8. Get a shell in the running container with this command:

```
docker exec -it orcanode_streaming_1 /bin/bash
```

where the string `orcanode_streaming_1` matches the name of the running streaming container. If successful, you should get a new prompt -- something like this: `root@4860bba5bb76:~#`

9. Execute commands to explore directories, files, and processes from perspective of the containerized running `orcanode` code, e.g.:

```
ls /tmp
ls /tmp/rpi_sunset_bay/hls
ls -lt --full-time /tmp/rpi_sunset_bay/hls/1717743618/
htop
...
```

## Upgrading the Dataplicity agent

If the [Orcanode Monitor dashboard](https://orcanodemonitor.azurewebsites.net/) shows yellow in the "Agent Version" column, it means a new Dataplicity agent version is available and the node should be updated.

Follow the [upgrade instructions](https://docs.dataplicity.com/docs/agent-upgrade-uninstall-data) to upgrade the agent software.

# Troubleshooting deployed hydrophone nodes

## Subscribing to hardware issue notifications

The [Orcanode Monitor](https://orcanodemonitor.azurewebsites.net/) continually monitors the health of each Orcasound node and sends notifications about potential hardware issues. Maintainers for each node can subscribe to notifications about nodes they maintain, as follows.

To get email notifications:

1. Go to the [Bot Notifications Zulip channel](https://orcasound.zulipchat.com/#narrow/channel/437061-bot-notifications).

2. In the Channels list at bottom left, click on the topic for the node of interest (e.g., "Orcanode Monitor: Orcasound Lab").

3. In the orange topic header on the right, click on the bell icon, and select "Follow". <img width="45" height="41" alt="ZulipBell" src="https://github.com/user-attachments/assets/980d72d6-6b91-49d5-85f1-0e43411ea35b" />

To request changes in which events result in posts into the Zulip channel, contact Dave Thaler.  Similarly, to get notifications
via alternate channels, such as SMS messages, contact Dave Thaler.

## General troubleshooting strategies for Orcasound nodes

About once a week, it's good to do verify that all nodes are still online and streaming live audio data from the hydrophone through cloud storage to the web-based player. Below are steps to conduct that weekly check and fix things when they break. 

If a node is offline, then either the node computer (e.g., Raspberry Pi) has lost power or its Internet connection. Power issues can arise if the whole site loses power, the battery backup fails, or the power over ethernet (POE) system fails. Internet can be lost if there's a WAN outage, the local router loses power, or there's a break in the ethernet connection. Finally, if you have power and ethernet, then you may need to login remotely to troubleshoot the streaming computer itself (e.g., the Raspberry Pi could have had an SD card failure that prevents the Dataplicity software from running).

### Step 1: Check node status

1. As of mid-2024 you can check on your node via the [Orcasound network status dashboard](https://orcanodemonitor.azurewebsites.net/) built by David Thaler.  Any cells that are red indicate a problem and can be clicked on for more information.  The "Up%" column in particular shows the uptime across the past week, and clicking on it will show the relevant set of events for the recent past.

2. If the network status dashboard shows the Dataplicity status as "Offline" (red), remote access will not be possible and logging onto [Dataplicity.com](https://www.dataplicity.com/app/) will also show it as offline.  In this case, jump to [Step 2: Resolve power & Internet issues](#step-2-resolve-power--internet-issues).

<img width="1316" alt="Screenshot 2024-04-09 at 2 54 45 PM" src="https://github.com/orcasound/orcanode/assets/14044595/9c14097b-6235-4da6-9544-7f3cdc7874af">

3. If the network status dashboard shows the Dataplicity status as "Online" (green) but the "S3 Stream" status is Offline or Absent, jump to [Step 3: Remotely restart the streaming](#step-3-remotely-restart-the-streaming). If needed, you can manually verify whether audio data are making it to the sponsored Amazon S3 streaming data bucket as follows:

* Look at the timestamp of the `latest.txt` file in the S3 bucket for Orcasound streamed data via the Quilt file viewer:
   * [Orcasound Lab](https://open.quiltdata.com/b/audio-orcasound-net/tree/rpi_orcasound_lab/)
   * [Andrews Bay](https://open.quiltdata.com/b/audio-orcasound-net/tree/rpi_andrews_bay/)
   * [North San Juan Channel](https://open.quiltdata.com/b/audio-orcasound-net/tree/rpi_north_sjc/)
   * [Port Townsend](https://open.quiltdata.com/b/audio-orcasound-net/tree/rpi_port_townsend/)
   * [Bush Point](https://open.quiltdata.com/b/audio-orcasound-net/tree/rpi_bush_point/)
   * [Sunset Bay](https://open.quiltdata.com/b/audio-orcasound-net/tree/rpi_sunset_bay/)
   * [Point Robinson](https://open.quiltdata.com/b/audio-orcasound-net/tree/rpi_point_robinson/)
   * [MaST Center](https://open.quiltdata.com/b/audio-orcasound-net/tree/rpi_mast_center/)

It should look something like this, with the timestamp in the lower right part of your browser:

![Screenshot 2025-07-16 at 11 35 28 AM](https://github.com/user-attachments/assets/6b7b5812-4fa0-4065-ac24-42b918b6fb27)

If it is not within 24 hours of the current time, then the node is offline, so *the player may loop in your browser*. (In version 3 of the live-listening app we are trying to remove/reduce this behavior, but some devices/browsers/caches remain susceptible.)

* Using the relevant link above, preview the `latest.txt` file by selecting it. Then copy the Unix epoch datetime from the preview which should look like this:

<img width="411" alt="Screen Shot 2022-11-10 at 3 21 43 PM" src="https://user-images.githubusercontent.com/14044595/201227430-6228374c-f4b2-4c36-848c-5cf7ad61b1a8.png">

Then navigate to the `hls` folder for the node of interest within the streaming bucket and paste/enter the epoch datetime into the search filter. This should list the S3 sub-directory object specified in the `latest.txt` file, which you can then select to see the latest manifest file (the one named `live.m3u8`). The sub-directory listing should look something like this:

<img width="440" alt="Screen Shot 2022-11-10 at 3 25 46 PM" src="https://user-images.githubusercontent.com/14044595/201227444-3c1287f4-a95b-416d-93dc-175915b35b40.png">

The date and time for the manifest file should be less than 1-2 minutes old if the node is live-streaming successfully. Here is an example from 11/10/2022 that suggests the Bush Point node is still offline; the latest update of the manifest file was about 2 days ago, on 11/8/2022!

<img width="489" alt="Screen Shot 2022-11-10 at 3 26 11 PM" src="https://user-images.githubusercontent.com/14044595/201227455-eb7f7c67-0896-421e-a710-4c74ee97d9a7.png">

### Step 2: Resolve power & Internet issues

Assuming the node is using the current (2023-24) Orcasound hardware and software solution, follow these steps to ensure the node has power and Internet access:

1. *Is the UPS (Uninterruptible Power Supply) plugged in and on?* If so, it should have a green light on. If not, plug it back in (if necessary) and turn it on by holding the power button down for a couple seconds. If it doesn't turn on, replace it.

2. *Is the POE (Power Over Ethernet) injector plugged in and on?* If so, it should have a solid green light on. If not, ensure the wall wart power supply is still plugged into the UPS (on the surge and battery side) and that the barrel connector at the termination of the wall wart's wire is inserted fully in the POE injector. If the green light doesn't turn on, then replace at least the wall wart, and possibly the POE injector as well.

Here is a photo of a UPS and POE injector in working condition:

![IMG_20180915_152603](https://github.com/orcasound/orcanode/assets/14044595/7789dfeb-00a8-4652-809e-d38cec70de08)

3. *If the UPS and POE injector lights are green*, proceed to the Raspberry Pi and examine the POE splitter. It should have a solid yellow or green light on indicating that power is reaching it from the injector via the ethernet cable. If the light is not on, try unplugging the ethernet cable, looking for corrosion, cleaning corrosion if necessary, and re-plugging the cable. If you find substantial corrosion and have a backup splitter, try swapping out the corroded one. If the splitter power light still isn't on (or there was no corrosion), look for damage along the existing ethernet cable and try replacing it. Finally, if a new cable doesn't resolve the issue, try replacing the splitter and/or injector.

4. *If the POE splitter has power*, then look at the Raspberry Pi where the USB C plug brings power to the Raspberry Pi from the POE splitter. The nearest LED should be solid red if the Raspberry Pi has power. If the red light isn't on, then try replacing the POE splitter and/or injector. If that doesn't work, replace the Raspberry Pi.

5. *If the Raspberry Pi has power*, then check that it also is getting an Internet connection. Look at the ethernet jack on the Raspberry Pi to see if the internet activity light (yellow-orange) is flashing intermittently. If it is not, try unplugging it, looking for corrosion, cleaning corrosion if necessary, and re-plugging the cable. If that doesn't work, consider replacing the POE splitter and/or injector and/or the ethernet cable connecting them.

6. *Is the SD card active?* Upon a successful bootup, you should see activity on the green LED immediately next to the red power LED. After the bootup period (about ~60 seconds), if the orcanode code is successfully reading data from the `pisound` device, the green LED should be intermittently, randomly flickering. If it is not (e.g. the green LED is lit continuously, you may have a bad Raspberry Pi or a corrupt SD card. Try the card in a different Raspberry Pi; if it works then the original Raspberry Pi isn't functional. Alternatively or additionally, try using a fresh Raspbian OS SD card to see if the Raspberry Pi boots up ok with it; if it does, then the orginal SD card with the orcanode code is corrupt.

7. *Is the Pisound HAT recognized as an audio device?* It is rare, but sometimes a Raspberry Pi will boot up, but not find an otherwise functional Pisound ADC. To double-check the Pisound board has been noticed by the Raspberry Pi, you can watch during bootup for a double red LED flash (adjacent to the XLR jacks) and/or run this command once you are logged in remotely as user `pi` (see next Step): `arecord -L` which should list about 5 entries related to the `pisound` audio device.

### Step 3: Remotely restart the streaming

There are two ways to do this.  The easier one (3a) is to simply restart the Raspberri Pi.  The more complex one (3b) is to restart the streaming container without restarting the Raspberry Pi.

Both procedures require you to be an Orcasound administrator. If you are not one and would like to be, please contact admin@orcasound.net .

#### Step 3a: Restart the Raspberry Pi

1. Access the node remotely via [Dataplicity.com](https://www.dataplicity.com/app/) (admin login required). If node is online, then the device on Dataplicity will be shown in green.

2. Click the button with three dots to the right of the node to see more options. <img width="74" height="84" alt="DataplicityMoreOptionsIcon" src="https://github.com/user-attachments/assets/1741dee3-373b-4f19-bd68-f49aba4c963a" />

3. Click the button with circular arrows to restart the node. <img width="70" height="82" alt="DataplicityRestartNodeIcon" src="https://github.com/user-attachments/assets/b636c319-5da4-40da-8b61-38829629d45e" />

#### Step 3b: Login remotely to restart the streaming container

1. Access the node remotely via [Dataplicity.com](https://www.dataplicity.com/app/) (admin login required). If node is  online, then the device on Dataplicity will be shown in green. Select it to enter a remote terminal. 

2. In your Dataplicity terminal, you should see a prompt like `dataplicity@raspberrypi:/$` Login using the node-specific credentials, e.g. with a command like: `su pi`

3. Upon successful login, change to the directory where the Docker container is invoked. It should be accessible either in ~/orcanode or ~/orcanode/node (depending on the version of the orcanode code that is installed on the node computer) — so use one of these commands to change directory:
‘cd ~/orcanode’ or ‘cd ~/orcanode/node’

4. Stop any currently-running containers with this command:
```docker-compose down``` 
and wait ~10 seconds for completion. 

5. Restart the container with this command: 
```docker-compose up -d```
and wait ~15 seconds for completion.

6. Wait about a minute and then verify that audio data are streaming successfully from the node (see other troubleshoot topics above). 

It may also be informative to remotely monitor the container processes, e.g. with the ‘htop’ command filtered for ‘ffmpeg’ (for the ADC process generating audio files and manifests) or the phrase ‘upload’ (for the file transfers to the S3 data buckets). If you need to study files within the running container (e.g. watching what is getting written to the /tmp file or examine logs), try this docker syntax for getting a shell in a running container: 

`docker-compose exec streaming bash`

If you find that audio data is successfully streaming to the cloud-based storage, but that there is no amplitude signal in the files (e.g. the orcasite player sounds like silence), you should double-check that the `.env` file is pointing ffmpeg to the right audio device name. You can use the `arecord -l` command to list the current audio devices. As of early 2025, for a node using the Pisound HAT for ADC, the `AUDIO_HW_ID` environmental variable line in the `.env` file should read:

`AUDIO_HW_ID=pisound` 

### Step 4: Check the Mezmo logs

If restarting the node does not work, check the Mezmo logs for more information on what is going on.

1. Go to the [Orcanode Monitor dashboard](https://orcanodemonitor2.azurewebsites.net/)

2. Click on the "Logging" cell in the table for the node in question.  If the cell is red ("Offline"), logging to Mezmo is currently down, and the Raspberry Pi may need to be restarted (see [Step 3a: Restart the Raspberry Pi](#step-3a-restart-the-raspberry-pi).

3. Look through the logs in the scrolling window for lines with a red "err".

If logging to Mezmo is still down even after restarting the node, but you can connect to the Raspberry Pi, check the Mezmo configuration as follows.

1. Remotely connect to the Raspberry Pi (e.g., via Dataplicity).

2. `su pi` and enter the password.

3. Do `docker ps` to find the logging container name.  It may be `node_logspout_1` or `orcanode_logspout_1` for example.

4. `docker exec -it node_logspout_1 env | grep -i host` (replacing the node name if needed) and verify the result shows the correct node name.  For example:

```
HOSTNAME=rpi_port_townsend
SYSLOG_HOSTNAME=rpi_port_townsend
```

5. If it instead shows something else, such as:
```
HOSTNAME=9a8b3725a20e
SYSLOG_HOSTNAME=
```
then fix it as follows.

6. Verify that `~/orcanode/node/.env` contains the correct value for NODE_NAME.  For example, `NODE_NAME=rpi_port_townsend`

7. Restart the container:
```
docker-compose down
docker-compose up -d
```
You can now repeat step 3 to verify it has the correct name.  Once it does, logging should succeed.