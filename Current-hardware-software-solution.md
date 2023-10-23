# Current Orcasound solution or live ocean listening

Optimization of real time streaming playback performance and cost of underwater and on-land infrastructure

***State of the art (5/9/2023):***

<img width="966" alt="Screenshot 2023-05-09 at 12 17 58 PM" src="https://github.com/orcasound/orcanode/assets/14044595/39b27396-845d-4334-925e-0968316297b5">

SV: Annotate image and get better lighting in green box!

From left to right: 

1. Black power cord: attach your Uninterruptible Power Source (UPS) into grounded AC power source.
2. Gray ethernet cable: connect your router input jack to a DSL or fiber or other modem with Internet access (upload bandwidth at least 1 Mbps, ideally 10 Mbps).
3. Thin black cords: plug your router and the Power-Over-Ethernet (POE) injector into the battery-back up side of the UPS. The hope is that the combined loads from your router and the POE injector will not exceed your UPS endurance before a local black-out has been resolved.
4. White ethernet cable: connect your router (any free port, usually #1-5) to the POE data-only jack
5. Blue ethernet cable: connect the POE data+power jack to the POE splitter that is powering your streaming computer.
6. Connect your hydrophone(s) to the Analog-to-Digital-Converter (ADC) input jack(s).

Finally, power up the UPS (usually by pressing the power button briefly, or for some models a couple seconds). 

[April 2018 blog post about Orcasound hard/soft-ware solution](https://www.orcasound.net/2018/04/27/orcasounds-new-live-audio-solution-from-hydrophone-to-headphone-with-a-raspberry-pi-computer-and-hls-dash-streaming-software/)

## Hydrophones


## On-land hardware



## Streaming software

SV: Add commands to ease SD card set up

1. Dataplicity (install via curl; and uninstall syntax)
2. Crontab 
3. .env edits


## 


# Archive of past solutions

Old but good ideas & lessons learned