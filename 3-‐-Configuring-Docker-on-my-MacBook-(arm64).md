# Introduction

Technically, this would have been my fourth entry for this course, but as I was working on the third (from a GitHub tab in my browser), the browser crashed, and I lost my progress... That made me step away from BCB420 for a day since I was frustrated, but I'm back now and deciding to write out my entries in VS Code and then copy it to GitHub.

## Objective

To install/configure Docker on my MacBook so I can continue course work on-the-go (i.e., on campus).

## Time Commitment

|   Estimated   |   Actual   |
| ------------- | ---------- |
|   90 minutes  | 50 minutes |

# Content

## Re-watching Lecture 1 (Docker)

I re-watched the first lecture to refresh my memory on Docker and how it works. This is mainly because the last entry I was writing (that didn't save) was focused on installing Docker on my MacBook, so I needed to refresh what Docker is about quickly and its little nuances.

Re-watching was useful because I'd forgotten how port forwarding works (i.e., `8787:8787`) in terms of which side of the colon corresponded to what. It's useful to know that I'm only really supposed to modify the number on the left (not for this course, but for future reference). Going forward though, I may start re-reading the notes instead of re-watching lectures just to be efficient in terms of my time.

## Installing Docker on my MacBook Air (M1)

Luckily, I had Docker installed on my device prior to this course since I wanted to see if I could use it for my BCB430 project. Sadly, that didn't work out, so Docker has just been left untouched on my device. I can't exactly pinpoint what's up because I need to communicate with an external camera for my project, but I'm not sure how to get Docker to pick up peripherals (that and the SDK for the camera is only for x86 systems...).

To check if Docker was still installed (since I know I've uninstalled and reinstalled here and there), I ran:
```sh
docker -v
```
Which returned version 24.0.7.

## Pulling the Course Docker Image

I found that the written book didn't mention the `arm64` bit when pulling the image for that class of devices (so I guess re-watching the lecture did pay off instead of opting to read). In light of this, I pulled the correct image for my system's architecture. Aside from the tag change, the commands are the same as when I was pulling the image on my Linux installation, which is explained in detail [[here | 2 ‐ Configuring Docker on my PC (Linux)#docker-hub]]. For a quick summary, I ran the following:
```sh
docker pull risserlin/bcb420-base-image:winter2024-arm64
docker run -e PASSWORD=password -v "$(pwd)":/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2024-arm64
```
In the same manner as the Linux setup, I visited http://localhost:8787 in my browser and could confirm that I successfully had it working on my MacBook and I no longer had a warning about performance issues due to emulation (since my initial attempt was using the standard `winter2024` tag, not the one with `-arm64` suffixed).

# Conclusions

Since it was more painless to set up on MacBook, I didn't learn too much aside from the importance of tags and a bit of a refresher regarding the parameters/arguments passed to the Docker CLI. Arguably, the biggest thing I pulled away here is I should work on my journal in any environment *other* than a web browser to avoid going through the shock of work just vanishing 😅.

# What's Next?

- [ ] Begin going through the R basics course content.

# License

This work is licensed under a [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/).