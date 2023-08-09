# Running harambot locally

## Set environment variables
To run harambot locally you will need to have the following environment variables set:
   ```
   export DISCORD_TOKEN='[YOUR DISCORD TOKEN]'
   export YAHOO_KEY='[YOUR YAHOO API CLIENT ID]'
   export YAHOO_SECRET='[YOUR YAHOO API CLIENT SECRET]'
   export DATABASE_URL='[YOUR DATABASE URL]'
   ```

## Running from PyPi

1. Install the harambot package using pip

        pip install harambot

2. Run the bot

        harambot

## Run with docker
1. Pull the image from docker hub
    
        docker pull dmcp89/harambot

2. Run the container

        docker run --name harambot \
        -e DISCORD_TOKEN=$DISCORD_TOKEN \
        -e YAHOO_KEY=$YAHOO_KEY \
        -e YAHOO_SECRET=$YAHOO_SECRET \
        -e DATABASE_URL=$DATABASE_URL \
        --rm dmcp89/harambot


## Run with docker-compose
The harambot repository contains a docker-compose file that can be used to run the bot locally. It will create a postgres database and run the bot in a container.

1. Clone this repository

        git clone git@github.com:DMcP89/harambot.git
        cd harambot

2. Run docker-compose up
    
        docker-compose up

## Run from source
1. Clone this repository

        git clone git@github.com:DMcP89/harambot.git
        cd harambot

2. Run the bot.

    ### On local machine
        make run
    ### With Docker
        make build-image
        make run-docker

# Running in the cloud 
Harambot supports the following cloud providers:
- [Render](#Render)
- [Heroku](#Heroku)


## Render

[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/DMcP89/harambot)

Click the button and fill out the form with your discord token and yahoo api client key and and secret.

## Heroku

[![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy?template=https://github.com/DMcP89/harambot)

Click the button and fill out the form with your discord token and yahoo api client key and and secret.

![heroku-deployment](https://raw.githubusercontent.com/DMcP89/harambot/main/assests/heroku-deployment.png)

Once the deployment is complete enable the dyno

![heroku-dyno](https://raw.githubusercontent.com/DMcP89/harambot/main/assests/heroku-dyno.png)



# Next steps
Once you have harambot running you can follow the [configuration](./Configuration.md) guide to add the bot to your discord server and configure your league.