Selfhosting Stremify locally is by far the best method to set up Stremify as it allows you to make requests from your own IP, therefore IP locked embeds/providers will not give you trouble as long as you watch from your local network.

## Prerequisetes
You need to have [``node`` & ``pnpm``](https://nodejs.org/en/download) installed on your system and optionally [``git``](https://git-scm.com/downloads).

### Installing node and pnpm
If you don't have node and pnpm, you can install it by following these instructions: 

Go to the node's [prebuilt installer page](https://nodejs.org/en/download/prebuilt-installer) and select a version based off of your OS.

Follow through with the setup wizard's installation instructions, upon being done, open a terminal and type.

``npm install -g pnpm``

Once that is done, in a new terminal window try doing ``pnpm -v``, if it says the command is not known try doing ``npx pnpm -v``, this will determine how you'd need to use pnpm based off of which one works.

## Downloading the source

Once you have installed them (if you didn't have them already), you need to download Stremify's source. This can be done by either running the following command in the terminal:
```sh
git clone https://github.com/stremify/stremify.git
```
**or** by going to [Stremify's GitHub Repository](https://github.com/stremify/stremify) and manually downloading the source from there.

## Installing packages

Once you have Stremify's code you can run ``pnpm i`` *or ``npx pnpm i``* to install the packages needed for Stremify to run.

> **Pro tip:** You can switch the providers library from the package.json file to any fork of it as you wish. *(or you can stick with the one Stremify uses by default)*

## Configuring Stremify
Refer to the environmental variables page.

## Running Stremify
Once you have configured Stremify you are now ready to run it by using the following command.
```sh
pnpm run start
```

Stremify should now be running on ``:3000``, however will be running without an SSL certificate which means you likely will not be able to use it in browsers. For information about how to achieve SSL refer to the next pages.