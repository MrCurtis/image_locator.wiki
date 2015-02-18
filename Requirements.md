<!-- [[_TOC_]] -->

## 1. The opportunity
[Médecins Sans Frontières](http://www.msf.org.uk/) and other agencies operating in disaster regions bring with them a great deal of relief materials and expertise but often find it difficult to discover where to deploy this relief most urgently. Typically expensive resources like helicopters and word-of-mouth are used. This app:
- consolidates information in a [Geographic Information System](http://www.qgis.org/en/docs/gentle_gis_introduction/index.html) that can be shared by multiple users on a LAN or wider area network with or without Internet connection
- automatically archives video and associated geographical information from drones or helicopter flights
- allows rapid triage of video from drones or helicopter flights pinpointing urgency of relief needs
- automatically [mosaics](http://gis.stackexchange.com/questions/79403/are-there-any-open-source-tools-for-the-processing-of-uav-images) video into an up-to-date aerial-view map layer

## 2. Architecture overview

- GIS database underpins everything with a HTTP API
- Multiple front-end apps (eg Javascript web-apps) talk to the GIS database via LAN, WAN or Internet:
  - Drone flight data uploader
  - Air Triage of a flight
  - Clinic front-end
  - Image mapper

## 3. Product specification
### 3.0. GIS

3.0.1. A reliable GIS database shall be selected that:

3.0.1.1. - can work with an Open Street Map layer

3.0.1.2. - can maintain a layer of satellite, drone, helicopter and other aerial imagery



### 3.1. Drone flight data uploader

3.1.1. Load all the still images in a directory into the database.

> 3.1.2. Load all the videos in a directory into the database.

3.1.3. Load the .KMZ (zipped .KML) file from AdruPilot from the directory into the database.

3.1.4. Allow the user to input the following metadata:

3.1.4.1. - a time offset between the Ardrino clock and the camera clock

> 3.1.4.1.1. (The time offset is best determined by finding the drone's take-off point in the AdruPilot flight data and the video frames and comparing those timestamps. The application should assist the operator finding that point in the video frames and then calculate the offset for the operator.)

> 3.1.4.2. - the angle from nadir that the camera points

> 3.1.4.3. - the heading that the camera points

> 3.1.4.4. - the camera lens type (eg GoPro Hero3 fish-eye).

### 3.2. Air Triage a reconnoissance flight

3.2.1. Side-by-side show:
- the flight pictures or video with video controls (Play/Pause, Forward/Rewind and progress bar)
- map showing relief needs layer pins and reconnoissance flight path
![Side-by-side landscape screen layout](http://image.slidesharecdn.com/airtriage-builtathack4good0-140210102738-phpapp02/95/slide-16-1024.jpg)

3.2.2. Clicking on the video (or touching on a tablet) pauses the video and allows the operator to select one or more of these needs, each marked with different colour pins:
- water
- food
- shelter
- medical
- protection

3.2.3. Additional textual information can be noted before saving the pin.

3.2.4. Clicking on a pin on the map pops-up a description of the relief needs at that location.
![Pop-up summary of a clicked map pin](http://image.slidesharecdn.com/airtriage-builtathack4good0-140210102738-phpapp02/95/slide-19-1024.jpg)

### 3.3. Automatic update of the aerial imagery map layer

[Mosaicing](http://www.vips.ecs.soton.ac.uk/index.php?title=Mosaicing_Digital_Images) aerial images onto map layer tiles is an intensive process, for example this part of Tacloban took a person several days to mosaic together after the 2012 hurricane:
![Drone image stitching of Tacloban manually took several days](http://image.slidesharecdn.com/airtriage-builtathack4good0-140210102738-phpapp02/95/slide-21-1024.jpg)

3.3.1. Automatically, or with minimum necessary human assistance, [mosaic photos and video frames](http://www.cse.ust.hk/~cstws/research/641D/mosaic/) onto an aerial-view map layer tiles in the GIS.