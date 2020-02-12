# Step by Step
## Download and install Heroku
Go to [heroku.com](https://heroku.com) and create a free account. Download also the CLI for your operating system. Make sure that you follow the instructions on their site.

## Git Clone Finalministry-Territories
You need git on your computer. Clone the latest version with git clone.

    git clone https://github.com/hydrogen2oxygen/Finalministry-Territories.git

### Get an update
Maybe you need an update, then perform a git pull.

    git pull

## Deploy on Heroku
### Create App
Give your app a good name, like example "_new-york-west-english_" (without the quotation marks)

    cd Finalministry-Territories
    heroku apps:create <name>
    git push heroku master

Note: alternatively you could push a feature branch for testing the newest features.

    git push heroku feature/version-1.0:master

A remote build should immediately be triggered and you see something similar to this at the end of the build:

    remote:        [INFO] ------------------------------------------------------------------------
    remote:        [INFO] BUILD SUCCESS
    remote:        [INFO] ------------------------------------------------------------------------
    remote:        [INFO] Total time:  20.671 s
    remote:        [INFO] Finished at: 2020-02-12T12:43:52Z
    remote:        [INFO] ------------------------------------------------------------------------