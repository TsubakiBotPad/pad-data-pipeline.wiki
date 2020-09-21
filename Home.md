Welcome to the pad-data-pipeline wiki!

If you want to set up the pipeline, it's a good idea to name your user `bot` so that you don't have to change any of the paths in `/cronjobs/shared.sh`. But you can also just change the paths there.

If someone ever takes over the pipeline, here are things you will need:
* An image of the digital ocean droplet hosting the pipeline/Tsubaki
* Credentials to this github account as well as some other accounts (we have a list in a discord channel)
* Three emoji servers - Tsubaki emoji 1, Tsubaki emoji 2, Tsubaki emoji monsters 1
* Ownership of the Tsubaki support discord server

You will have to get an AWS account and update your info in `secrets.sh`. Here are places where the cdn path is stored and will have to be updated:
* padinfo cog in Tsubaki

We'll try to keep this list updated.