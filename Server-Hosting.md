> :warning: **This is a draft!**

## Warning

COPYRIGHT,...

## TLDR

**TODO**

## Content

- [Hosting Approaches](#Hosting%20Approaches)
  - [Manual](##Manual)
  - [Container based](##Container%20based)
    - [Using the provided Image](###Using%20the%20provided%20Image)
    - [Building and Updating the Image](###Building%20and%20Updating%20the%20Image)
- [Make my Server available for others](#Make%20my%20Server%20available%20for%20others)
  - [Self Hosting](##Self%20Hosting)
    - [Open ports in your Router](###Open%20ports%20in%20your%20Router)
    - [Using the Hamachi Application](###Using%20the%20Hamachi%20Application)
    - [Ngrok Tunneling](###Ngrok%20Tunneling)
  - [Using a Cloud-Provider](##Using%20a%20Cloud-Provider)
    - [Google Cloud](###Example%20Setup%20using%20Google%20Cloud)


### Using the provided Image

**TODO**

### Building and Updating the Image

# Hosting Approaches

## Manual

JDK blabla

**TODO**

## Container based

Docker blabla

### Using the provided Image

**TODO**

### Building and Updating the Image

How to update the Upstream image?

**TODO**

# Make my Server available for others

## Self Hosting

### Open ports in your Router

:bangbang: This approach is very insecure and can be exploited easily by hackers! 

**TODO**

**Advantages:**
- Fast Setup
- Can be started and stopped on demand (i.e. only if your friends want to play)
- No command line experience required
- Constant domain if your are using a DynDNS Service

**Disadvantages:**
- Your Computer has to be running all the time (unless you are using i.e a Raspberry Pi)
- VERY INSECURE

### Using the Hamachi Application

**Instructions:**
1. Download the LogMeIn Hamachi client for your system: https://www.vpn.net
2. Run the Installer
3. On some OSes: Reboot to enable required system extensions
4. How to use the Client?
  - For hosting a Server:

    1. Launch the Hamachi Client
    2. ?

  - For connecting to a Server:

    1. Launch the Hamachi Client
    2. ?

**Advantages:**
- Very secure
- Easy to use if you just want to play with some of your friends
- No command-line experience required

**Disadvantages:**
- You and your friends need to install the Software and create an Account (Time consuming)
- Hamachi Networks will not stay open all the time
- Your Computer has to be running all the Time (unless you are using i.e a Raspberry Pi)

### Ngrok Tunneling

**Instructions:**
1. Download the Ngrok application from https://ngrok.com/download
2. Unzip the executable to a some directory (On Linux: `tar xvf ngrok*.tar` or similar)
3. Either move the `ngrok` binary to a directory which is in your systems `PATH` or make sure that you run the following commands
4. Sign up for an account on the https://dashboard.ngrok.com/login website. (Required in order to open TCP tunnels)
5. Login to find your `authtoken` in the Dashboard: https://dashboard.ngrok.com/get-started/setup
6. Run the following command with your `authtoken` inserted a single time: `./ngrok authtoken __________________`
7. Start the Minigolf Server as usual: `java -jar ...`
8. Open the TCP Tunnel: `./gnrok tcp 4242` (Replace `4242` here if your are using a non-default port)
9. Find out the *Forwarding URL* and *Port* and share them with your friends (i.e. `2.tcp.ngrok.io:18811`)
10. Have fun!

**Advantages:**
- Fast Setup
- Relatively secure
- Your friends do not have to deal with Ngrok at all

**Disadvantages:**
- You have to create an Ngrok account (Which is pretty easy) and download the tool
- Ngrok Tunnels are not persistent over a very long time
- Your Computer has to be running all the Time (unless you are using i.e a Raspberry Pi)
- Needs some experience with the command-line

## Using a Cloud-Provider

**Advantages**
- Many providers available
- Server is available all the time
- You can give you server a static ip or domain

**Disadvantages**
- Monthly Costs for the Cloud provider (Only minimal if you have chosen the right machine type)
- Needs IT/Linux-Experience
- Maintenance required for security updates,..

:warning: *I do not take any responsibility for unexpected costs due to a wrong setup or changes at these cloud services* :warning: 

### Example Setup using Google Cloud

**TODO**



