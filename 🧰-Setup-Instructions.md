# Introduction

> _🚧 Work in progress 🚧_

## STEP 0: Install Custom Plugins

Before you can use these flows, you will need to install a few custom plugins
that I've written. There are currently pending pull requests for these plugins
in the tdarr-plugins repo, but until they are merged, you will need to create
custom plugins in your Tdarr instance and copy/paste the code from the links
below.

There are three plugins you need to install:

1. [jordy_Remove_Audio_By_Codec_Channels.js](/plugins/jordy_Remove_Audio_By_Codec_Channels.js)
2. [jordy_Upmix_Mono_to_Stereo.js](/plugins/jordy_Upmix_Mono_to_Stereo.js)
3. [jordy_filter_by_audio_codec_and_channels.js](/plugins/jordy_filter_by_audio_codec_and_channels.js)

Please refer to the [[🕹️ Custom Plugins (beta)]] wiki page for install
instructions.

## Step 1: Flow Creation

There are 8 total flows that work in sync with each other. You'll need to make
them all.

0. 🧠 Controller Flow - The main brain that controlls all of the other ones
1. 👋 Initialization
2. 💬 Subtitle Cleaning
3. 🎧 Audio Cleaning
4. 🔊 Audio Transcoding
5. 📼 Video Transcoding
6. 🛎️ Notifications
7. 🧼 Cleanup

Creation is a fairly straight forward process: Under `Flows > Flow +`, scroll to
the bottom of the modal and paste the coorosponding json file into
`Import JSON Template`. Repeat for each flow.

## Step 2: Design Your Personal System

My setup, just like yours, is
[unique to me](https://github.com/jordanlambrecht/modular-tdarr-flows/wiki/%F0%9F%8D%AD-My-Setup-vs.-Your-Setup).
You may have a thousand nodes, or you may be running everything off of the same
computer. Take some time to think through this and map out your system.

## Step 3: Hunt Down Worker Tags

Once you have your server/node system mapped out, you need to go through all of
the flows and plan accordingly. At the top of each page, there is a count of the
total number of worker tags in that flow that need to be tracked down and either
disabled or modified. It's kind of like a nerdy version of Where's Waldo. Enjoy.

## Step 4: Library Setup

Begin to add your libraries. I recommend straying away from root folders and
adding things on a show-by-show basis. It's a bit untested still, but if you
want to do something like process all movies, you can add a blank file named
.tdarr_ignore to each movie subfolder you do not want processed.

1. Decide if you want to to enable `Folder Watch`. I have it enabled for shows
   that are still on the air, and disabled for ones that are not.
2. Enable `health checks`, `Closed Caption Check`, `MediaInfo`, and
   `Closed Caption Check`.
3. Add your transcode cache, i.e `/temp`.
4. Under `Transcode Options`, toggle on `Flows` and select `🧠 CONTROLLER FLOW`.
   If you are wanting to perform a single flow on a library, set the flow you
   want instead. The system is designed to handle either.
5. Construct all of your
   [variables](https://github.com/jordanlambrecht/modular-tdarr-flows/wiki/%F0%9F%A7%AE-Variables)
   under the `Variables` tab.
6. Begin processing content by going to `Options > Scan New`.
7. You should be good to go. Go outside or kiss a girl or something.
