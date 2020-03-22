A few notes on setting up Linux machines to work remotely from Massey, for the most part, I am assuming you a   Massey Dekstop (code to run on this computer has a blue square: ![#004B8D](https://placehold.it/15/004B8D/000000?text=+)) running Linux and a home computer, possibly running Windows 10 (code to run on this computer has a green square: ![#73C322](https://placehold.it/15/73C322/000000?text=+))


# Get on the VPN

![Massey's diagram](https://www.massey.ac.nz/massey/fms/ITS/Images/Security/SSL%20Diagram.png?4B5399F448DC99C6929BA7044114C33D)

The massey network has a firewall, which means you can only access machines from within the network. For any of this to work from home you'll need to be able to log in to the Massey VPN (effectively moving all your internet traffic through Massey's network). So, first [apply for access to the network from here](https://www.massey.ac.nz/massey/staffroom/national-shared-services/information-technology-services/network/vpn/vpn_home.cfm), putting down Catherine Norman's details as the SFS authoriser.

![#73C322](https://placehold.it/15/73C322/000000?text=+) [Install the VPN client on you home computer while you wait to confirm access](https://www.massey.ac.nz/massey/staffroom/national-shared-services/information-technology-services/help/faqs/sslvpn/sslvpn_home.cfm). This should give you a little app that allows you to log into the VPN and access the Massey network

# Get SSH server installed on your Massey computer

Now you need to install a server on your Massey computer to allow access from a remote computer. SSH (secure shell) is the tried and true way to log into your machine over the network. Install it an set it up like so

![#004B8D](https://placehold.it/15/004B8D/000000?text=+)
```sh
sudo apt-get install openssh-server
```

Check that it worked and has set up the server by logging in from your Massey computer

![#004B8D](https://placehold.it/15/004B8D/000000?text=+)
```sh
ssh localhost
```

A bit inception-ish, but this should ask for you username and allow you to log into a new shell... from your own computer. There is not reason to do this usually, but nice to test that it's working. 

Next look at your computer and make a note of the IT number. There should be a big sticker with the Massey logo including an Asset Number with a form like "ITXXXXX" where X's are numbers. This name is also the address of your computer on the massey network. Test logggin in with this address

![#004B8D](https://placehold.it/15/004B8D/000000?text=+)
```sh
ssh itXXXXX
```

# Set up an ssh client on your home computer. 

If you want to log into you Massey computer from home, you'll need some sort of ssh client on your home computer. On my Windows laptop I use [Windows Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/install-win10) to have a native Linux shell on my laptop ([and this much prettier terminal makes it OK to look at](https://github.com/mskyaxl/wsl-terminal). If you want a lighter-weight solution you could [install puTTY](https://www.putty.org/).

If you go the full Linux way (virtual box or Windows Subsytem) then you can install a command-line ssh client

![#73C322](https://placehold.it/15/73C322/000000?text=+)
```sh
sudo apt-get install ssh
```

Which should make it easy to ssh into your computer once you are on the VPN

![#73C322](https://placehold.it/15/73C322/000000?text=+)
```sh
ssh massey-computer-user-name@ITXXXX
```

it can be a pain to remember the username and IT number, so set up a some host information in the file `~/.ssh/config` to add something like this (host is an arbitrary, call it what you like)

![#73C322](https://placehold.it/15/73C322/000000?text=+)
```ini
Host massey
    HostName ITXXX
    User [massey-desktop-user-name]
```

Then you can just log in like 

![#73C322](https://placehold.it/15/73C322/000000?text=+)
```sh
ssh massey
```

# Download files from your Massey computer. 

Once you have ssh setup, it should be easy to download files to look at them and or analyse them with programs on your home computer. `scp` is like `cp` but over the the securey connection. To download something from your home directory you need to do something like this (the format is [host]:/path/to/file and tilde is OK to use).

![#73C322](https://placehold.it/15/73C322/000000?text=+)
```sh
scp massey:~/project/analysis/ms/figures/Fig1A.png .
```

(Note, If you don't set up an `.ssh/config` you'll need to give your username too, something like `david@ITXXXXX:~/..`.

If you odn't have a shell setup on your home computer, there are a lot of graphical scp clients (I have one called "cyberduck" which is... OK I guess?).

# Set up RstudioServer

If you use R a lot, especially to make plots. You'll find the lack of a graphics window over ssh a pain. One way to solve this is to run the Rstudio Server from your massey desktop. Start by installing it and getting it up and running, [following their instructions for Ubuntu > 18](https://rstudio.com/products/rstudio/download-server/debian-ubuntu/):

![#004B8D](https://placehold.it/15/004B8D/000000?text=+)
```sh
sudo apt-get install gdebi-core
wget https://download2.rstudio.org/server/bionic/amd64/rstudio-server-1.2.5033-amd64.deb
sudo gdebi rstudio-server-1.2.5033-amd64.deb
```

This should start a web server that shares a Rstudio session. Check it's working from your Massey computer by navigating to the this URL![#004B8D](https://placehold.it/15/004B8D/000000?text=+)
http://localhost:8787/

It will ask for your username and password (the ones for your desktop) and launch a session. You can confirm this works from your home machine after logging into the VPN by navigating to ![#73C322](https://placehold.it/15/73C322/000000?text=+)http://itXXXXX:8787/




