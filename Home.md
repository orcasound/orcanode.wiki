Welcome to the `orcanode` wiki, a subset of the [top-level Orcasound organizational wiki](https://github.com/orcasound/.github/wiki).

Here we provide some *bioacoustic context* for the open source code in this repository built by the [Orcasound community](https://www.orcasound.net/support/#hack), as well as *technical details* to support the use of our free code for passive acoustic monitoring and the deployment of low-cost hydrophones to accelerate marine bioacoustics, science, and conservation. For details about the ongoing development of the code and to contribute, please see the [README](https://github.com/orcasound/orcanode) and [Issues](https://github.com/orcasound/orcanode/issues).

# Motivation for orcanode

The `orcanode` code was first written in 2018 to generate a live audio stream for monitoring the critical habitat of the Southern Resident Killer Whales (SRKWs) within the inland waters of Washington (USA) at three locations. Short-term goals for this repo include: using free open source tools like [ffmpeg](https://ffmpeg.org/) as much as possible; providing data in formats like HLS and DASH that optimize playback on any combination of operating system, device, and browser in the Orcasound web app ([production site](https://live.orcasound.net/) | [orcasite source code](https://github.com/orcasound/orcasite)); and, utilizing low-cost cloud-based storage and operations to make reuse of our free open source code more economical. 

A longer-term goal is to increase our collective listening capabilities throughout the range of the SRKWs, from Monterey Bay in California (USA) to Haida Gwaii in British Columbia (Canada) at the border with Southeast Alaska. Luckily, there is a growing suite of hydrophones (underwater microphones) deployed in this part of the northeast Pacific ocean that are capable of streaming data live or in near real time. We maintain a [shared Google map of live hydrophones in the NE Pacific](https://www.google.com/maps/d/u/0/edit?mid=1jAc74fEyRyznLXXP5Mpq3tk5daE&usp=sharing), especially across the SRKW range, as well as links to potential live or near real time data sources.

<img width="376" alt="Screen Shot 2022-08-30 at 12 57 13 PM" src="https://user-images.githubusercontent.com/14044595/187531570-36c4b5da-dfc1-4fc1-ace8-f52d3a48b585.png">

## USA data sources

* SRKW monitoring by Orcasound (inland WA)
  * [Google map of extant/planned Orcasound hydrophone network nodes](https://www.google.com/maps/d/edit?hl=en&mid=1jAc74fEyRyznLXXP5Mpq3tk5daE&ll=48.10276342098504%2C-123.09325459680556&z=9); 2022 Q4 screenshot:
<img width="683" alt="Screenshot 2023-02-23 at 5 33 07 PM" src="https://user-images.githubusercontent.com/14044595/221070450-9f925b89-3243-4d96-ac4f-1c04c9f63579.png">

  * Three 2023 production nodes: 
    * Orcasound Lab (Haro Strait), Port Townsend, Bush Point (Whidbey Island), Sunset Bay (between Edmonds and Mukilteo, WA)
    * [Latitudes and longitudes of current nodes](https://github.com/orcasound/orcasite/wiki/Administration-guide#current-feed-table-values)
  * Three 2023 development nodes: Point Robinson (Vashon Island), north San Juan Channel, and the MaST Center (Redondo Beach)

* SRKW monitoring (outer coast, US)
  * Oregon coast OOI/RSN nodes
    * Eventually we should build a separate page for all OOI/RSN hydrophones of interest, but for now:
    * [Karan's 2022 GSoC project for Orcasound](https://gist.github.com/karan2704/1f1827728d9ad6d179dc9d09a970de8e#phase-2): increase access to OOI hydrophones

    * OOI Regional Cabled Array map:
<img width="900" alt="Screenshot 2023-02-23 at 5 26 22 PM" src="https://user-images.githubusercontent.com/14044595/221069513-a0599c42-4de1-427b-be2e-1608fc823dfb.png">

  * California coast
    * MARS mooring in Monterey Bay, CA (John Ryan)
      * Live audio: [MBARI Soundscape Listening Room](https://www.mbari.org/soundscape-listening-room/) (mp3 stream via ??)
      * Archived audio: [AWS Open Data Registry](https://registry.opendata.aws/pacific-sound/) (AWS sponsored open data registry; near real time, latency of ~1 day)
      * [Orcasound Trello card with background, links](https://trello.com/c/5KbiUMXe)

## Canadian data sources

In addition to distilled links and resources below, see this [Orcasound blog post with shortcuts to 24/7 cabled hydrophone deployments in BC, Canada](https://www.orcasound.net/2018/03/29/shortcuts-for-listening-to-the-canadian-pacific/).

* SRKW monitoring (inland waters and outer coast, BC)
  * [BC Hydrophone Network](https://www.bcwhales.org/bchydrophonenetwork) with archived data access/visualization via [whalesound.ca web site](https://whalesound.ca/) and its [interactive map](https://whalesound.ca/map/) (launched fall, 2023)
    * CetaceaLab (Northern BC)
    * Bella Bella (Central BC)
    * [OrcaLab](orcalab.org) (Johnstone Strait, north end of Vancouver Island)
      * [Live listening community room](http://www.orca-live.net/community/index.html)
      * [Raw audio feed]() (RealPlayer-based?)
    * SIMRES (2 hydrophones in Boundary Pass, deployed from east Saturna Island)
      * MP3 live stream ([SIMRES web site embed](https://simres.ca/) | [raw stream URL](https://liveplatform.ca:8443/stream))
      * [Trello card documenting system](https://trello.com/c/w06gkka5/101-simres-2022)
  * First Nations
    * <img width="65" alt="Screenshot 2023-02-24 at 11 47 21 AM" src="https://user-images.githubusercontent.com/14044595/221276856-9eb5ab48-c0e5-47a8-8830-cb31b9006be0.png"> Sciences, Leadership Council
  * Ocean Networks Canada (ONC) nodes (Strait of Georgia and off SW coast of Vancouver Island)
    * As of 2023: 3-hour delay for public per DFO request
    * [ONC data portal](https://data.oceannetworks.ca/home) (version 3.0 in 2022)
    * [Ocean Networks Canada API](https://wiki.oceannetworks.ca/display/O2A/Oceans+3.0+API+Home)
    * [ONC hydrophone data search UI](https://data.oceannetworks.ca/SearchHydrophoneData)
  * DFO deployments?
    * John Ford's place north of Nanaimo?
    * Other 24/7 locations managed by James Pilkington?
  * JASCO and SMRU deployments, e.g. Underwater Listening Stations?


# Software and open data

## Live streaming

* Low-latency "live" streaming from Orcasound hydrophones is the main purpose of the [orcanode repository](https://github.com/orcasound/orcanode). The [orcanode README](https://github.com/orcasound/orcanode/blob/master/README.md) has info about our architecture, adding a node, and running tests locally and in the [dev.orcasound.net subdomain](https://github.com/orcasound/orcanode/blob/master/README.md#running-an-end-to-end-test); the [orcanode wiki](https://github.com/orcasound/orcanode/wiki) has background info and [trouble-shooting guidance](https://github.com/orcasound/orcanode/wiki/Administration-of-network-nodes#general-trouble-shooting-strategies-for-orcasound-nodes).
* Playback of the live streams happens through [Orcasound's live-listening web app](https://live.orcasound.net/). The code for the web app can be found in the [orcasite repo](https://github.com/orcasound/orcasite) where you'll also find documentation in the README and wiki.

## Playback of archived data

* [orca-hls-utils](https://github.com/orcasound/orca-hls-utils) -- package for streaming live Orcasound data or archived HLS segments from a past datetime range

## Open access data

  * [AWS Open Data Registry](https://registry.opendata.aws/orcasound/)
  * [Data access to live-streaming S3 bucket via Quilt.com](https://open.quiltdata.com/b/streaming-orcasound-net)
  * [Data access via AWS CLI](https://github.com/orcasound/orcadata/blob/master/access.md)

# Hardware and field deployment

At Orcasound we strive to be open about our hardware innovations, as well as software ones. So, in this section, you can find practical information about how to add different kinds of nodes to marine bioacoustic networks. 

## Hydrophones and data acquisition hardware

* [Current open hardware/software solution](https://github.com/orcasound/orcanode/wiki/Current-hardware-software-solution)
* [Hydrophone system specs](https://github.com/orcasound/orcanode/wiki/Hydrophone-hardware-specs:-costs---calibrations): Sources and costs of hydrophones, cables, and data acquisition systems, as well as calibration curves for hydrophones we know and/or love...
* [2018 Orcasound hardware solution](https://www.orcasound.net/2018/04/27/orcasounds-new-live-audio-solution-from-hydrophone-to-headphone-with-a-raspberry-pi-computer-and-hls-dash-streaming-software/) (blog post describing our hardware solution that's worked for >5 years)
* [2022 low-cost hydrophone project](https://github.com/orcasound/orcanode/wiki/Low-cost-smart-hydrophone-project): insights from an innovation project funded through Experiment.com

### CRT SQ26-08 power via the Pisound ADC

* [Pisound 6V bias power jumpers](https://community.blokas.io/t/soldering-the-5v-bias-jumpers/308/1)
* [Joe Olson adds resistors](https://community.blokas.io/t/bias-power-at-6-0v-instead-of-5-0v-after-soldering-jumpers/544/7) to reduce voltage to <~5.0V for the SQ26-08

## Hydrophone deployment guides, tips, and tricks

### Orcasound deployment strategies

#### Dock-of-convenience techniques

**Deployments that leverage existing structures**

Examples: Port Townsend, Seattle Aquarium, Neah Bay, Bush Point, MaST Center, Sunset Bay

The Labcore-40 hydrophone deployed from 2007-2011 at the Seattle Aquarium was one of our longest-lasting hardware configurations. The hydrophone was simply dangled between two of the pilings underneath the outer section of the pier with the computer getting power and internet access in the non-public "breezeway." The only failure there occurred when Scott waited too long to de-foul the cable and it broke from the weight of anemones and mussels! Here are a few record shots:

![IMG_20190731_134920](https://github.com/user-attachments/assets/5f89ae4a-f6d2-4ba3-933a-9ae94efb5df0)

![IMG_5994 JPG](https://github.com/user-attachments/assets/b13729b5-d27d-4868-9aee-4f97f0f5d48f)

![IMG_1694 JPG](https://github.com/user-attachments/assets/a6b642f0-1538-4479-9ea9-507ce0182d27)


#### Crack-of-convenience techniques

**Deployment through high-energy rocky intertidal environments**

Based on ~20 years experience from Val Veirs at Orcasound Lab (and previous lessons taught at Lime Kiln by Professor Neptune during winter quarter...

Examples: Orcasound Lab, Lime Kiln, North San Juan Channel


#### Trenching techniques

**Deployment through sandy/gravel intertidal environments**


#### Experimental techniques

**A catalog of other deployment strategies and ideas**

1. Clothesline technique
2. Buoyed solutions (link to Bainbridge project?)


### Tips & tricks
* Paul Spong's garden hose trick
  * Ask Paul/Dave for a photo from Johnstone Strait (including any connection to the hydrophone and deployment methods sub- and inter-tidal)
  * Synopsis of 1st experiment at Orcasound Lab
  * Synopsis of 1st experiment at Sunset Bay
* Sea to Shore philosophy and approach: invest in cable that will last indefinitely! (e.g. ~$4k of cable per node, proven to last 5-10y in deep ocean)
* DFO tactic (described by James Pilkington): (HTI?) cable within braided hose, within ~0.5cm thick [spiral chafe guard](https://needfitting.com/blog/Knowledge/which-is-the-best-way-to-protect-hydraulic-hoses-against-abrasion) (e.g. polyethelene [NEXwrap](https://echelonsupply.com/commercial/Data_Returns/detail_company.asp?prod_id=200345&id=12)), within leaded line to create
* Panty hose trick for flow noise reduction
  * Orcasound coat-hanger technique
  * CRT 3D-printed cage
* [Lon's saltwater-ground method](https://github.com/orcasound/orcanode/wiki/Tricks-of-the-trade#lons-saltwater-grounding-method) (to reduce 60Hz hum from nearby AC power systems)
