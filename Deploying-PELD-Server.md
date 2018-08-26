# Deploying your own PELD-Server

This guide will walk you through how to deploy your own PELD-Server instance using Docker, as well as setting up automatic cert renewals with [certbot](https://certbot.eff.org/)

## Getting started

These steps are the basics for setting up any ESI app, so you shouldn't need any additional details for these steps.

1. Provision your server (VPS, AWS EC2, etc.), any flavor of linux should do
2. Register your domain, point it to your server
3. Create your app on https://developers.eveonline.com/
    * You need to add the following ESI scopes for PELD-Server to work:
        * `esi-fleets.read_fleet.v1`
        * `esi-fleets.write_fleet.v1`
    * Make sure your callback URL is `https://YOUR_URL/sso/callback`
    * Copy your Client ID and Secret Key somewhere, you will need them later

## Getting the code

From where ever you want to store the app, run:  
`git clone https://github.com/ArtificialQualia/PELD-Server.git`  
then  
`cd PELD-Server`  
All the following steps assume you are in the PELD-Server directory