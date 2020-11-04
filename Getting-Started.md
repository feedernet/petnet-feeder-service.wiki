Before we get started on the nitty gritty of setting up your first instance, let's make sure we all understand how this system works at a high level. It will help immensely if you need to do any troubleshooting down the road.

## The Parts of the Puzzle

There are 4 major parts of this system:
1. **You:** This includes your phones and computers.
1. **Your Feeder(s):** That hunk of plastic with the red ring.
1. **This Service:** This is where the heavy listing of actually communicating with the feeder happens.
1. **HTTPS Proxy:** Something needs to handle making you-to-service and feeder-to-service communication secure, this is the HTTPS proxy.

## How the Puzzle Comes Together

Your phones and computers will only ever communicate directly with the HTTPS proxy to ensure your data is always secure. The feeder will communicate with both the proxy and the project directly. The proxy will provide the same HTTPS security it does for your devices and will talk to the project over an encrypted messaging protocol called MQTTS.

# Setting Up Your First Instance

This project can be deployed in a variety of ways and is configurable to fit your existing infrastructure. We are going to cover a basic setup situation to keep it simple, but check out the configuration variables in `feeder/config.py` if you want to get more advanced.

Note: These instructions are written with Raspberry Pis in mind.

1. If you don't already have Docker installed, follow the instructions [here](https://docs.docker.com/engine/install/debian/#install-using-the-convenience-script).
1. Install docker-compose:
   1. `sudo apt install libffi-dev libssl-dev python3-dev python3 python3-pip`
   1. `sudo pip3 install docker-compose`
1. Create a folder in your home directory and move to it.
   1. `mkdir petnet-feeder-service`
   1. `cd petnet-feeder-service`
1. Copy the [example compose file](https://github.com/petnet-independence-project/petnet-feeder-service/blob/master/sample/docker-compose.yaml) into a new file `docker-compose.yaml` in this folder.
   1. You will need to choose an image based on your device.
   1. Also, you may need to change some of the variables in the "environment" section to fit your setup.
1. Create a data directory and copy the [sample Nginx configuration](https://github.com/petnet-independence-project/petnet-feeder-service/blob/master/sample/nginx.conf) to `data/nginx.conf`.
1. Start just the project container: `docker-compose start -d petnet-feeder-service`
   1. This will allow the application to generate the necessary certificates for the SSL proxy to use.
   1. Check the logs to ensure there are no errors: `docker-compose logs petnet-feeder-service`
1. Bring the rest of the compose file up: `docker-compose up -d`
   1. The frontend should be available at https://<your_ip> 