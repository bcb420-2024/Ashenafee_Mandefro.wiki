After being notified that my repository was created, I added a Wiki. The wiki contains a short bit of background about myself with links for those who want to explore. It also contains my contact information, if necessary.

# Introduction

## Objective

To set up Docker on my PC, ideally integrated with VCS so I can work from my laptop when I'm on-the-go.

## Time Commitment

|   Estimated   |   Actual   |
| ------------- | ---------- |
|   60 minutes  | 30 minutes |

# Content

## Installation

On my Linux installation, I've luckily got Docker set up on it from *trying* to use it in the past. Since my installation is of elementaryOS 7.1, I *initially* followed instructions for how to install Docker on any **Ubuntu-based** Linux distribution (which elementaryOS is). However, the instructions on the Docker website didn't work, so I did some browsing until I found [this](https://www.reddit.com/r/elementaryos/comments/12jjy4u/comment/jfyf17h/?utm_source=share&utm_medium=web2x&context=3) Reddit comment by [/u/simple-explanation](https://www.reddit.com/user/simple-explanation/).

Below is a modified version of their instructions.

1. Install prerequisites.
```sh
sudo apt install -y ca-certificates curl gnupg lsb-release
```

2. Make a directory to store the keys.
```sh
sudo mkdir -p /etc/apt/keyrings
```

3. Download the key for the Docker repository.
```sh
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
```

4. Add the Docker repository.
```sh
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu jammy stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null`
```

5. Update your list of repositories.
```sh
sudo apt update -y
```

6. Install Docker Desktop.
```sh
sudo apt install ./docker-desktop-4.18.0-amd64.deb
```

## Docker Hub

Following the instructions on our Quercus, I pulled the `bcb420-base-image` Docker image provided [here](https://hub.docker.com/r/risserlin/bcb420-base-image) and ran it locally. Below are the commands I used:

1. Pull the `bcb420-base-image`.
```sh
docker pull risserlin/bcb420-base-image
```

2. Run the container.
```sh
docker run -e PASSWORD=... -v "$(pwd)":/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image
```

After the container was running, I visited http://localhost:8787 in my browser, signed in to the web RStudio using `rstudio` as the username, and entered `PASSWORD` (above) as my password.

## Fixing Permissions

In this environment, I tried to create a throwaway RNotebook but was getting permission errors when attempting to create the file in the base directory and also the `projects/` directory. After some digging, I came across [this](https://stackoverflow.com/a/44142648) comment on StackOverflow which taught me to suffix the volume part of the `docker run` command with `:z` since my system uses SELinux (I didn't know this prior). I'm not too sure what SELinux is, but for this activity, I didn't explore it further.

Once I was able to save and edit files (and view them in my host OS), I created a throwaway RNotebook, saved it, double-checked if it saved on my filesystem, and if I could access it again after restarting the container.

## Version Control (VCS)

From looking around the Docker RStudio interface (i.e., to see if any features are disabled in this delivery), I found you can enable VCS as if you're on any RStudio project (when a `.RProj` is opened. This means I've got no setup to worry about on this end - it's just Git and GitHub as usual.

# Conclusions

Although I didn't do the explicit installation during this activity, I remember when I was trying it out, finding the specific instructions for my system was difficult, especially since Linux has so many 'flavours'. Keeping a bookmark to that Reddit post showed me how useful it is to keep a trail of resources (emphasis when there's seemingly nothing else out there that helps)! I also learned that I don't *need* the separate step of pulling the Docker image and that I could just jump to using `docker run`.

# What's Next?

- [x] [[Configure Docker on my MacBook. | 3 ‐ Configuring Docker on my MacBook (arm64)]]
- [x] Begin going through the R basics course content.

# License

This work is licensed under a [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/).