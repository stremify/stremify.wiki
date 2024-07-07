# Selfhosting Locally
Selfhosting Stremify locally is by far the best method to set up Stremify as it allows you to make requests from your own IP, therefore IP locked embeds/providers will not give you trouble as long as you watch from your local network.

## Prerequisetes
You need to have [``node`` & ``npm``](https://nodejs.org/en/download) installed on your system and optionally [``git``](https://git-scm.com/downloads).

## Downloading the source

Once you have installed them (if you didn't have them already), you need to download Stremify's source. This can be done by either running the following command in the terminal:
```sh
git clone -b v2.7 https://github.com/stremify/stremify.git
```
**or** by going to [Stremify's GitHub Repository](https://github.com/stremify/stremify) and manually downloading the source from there. (make sure to download v2.7)

## Installing packages

Once you have Stremify's code you can run ``npm i`` to install the packages needed for Stremify to run.
::alert{type="info"}
**Pro tip:** You can switch the providers library from the package.json file to any fork of it as you wish. *(or you can stick with the one Stremify uses by default)*
::


## Configuring Stremify
::alert{type="info"}
Refer to the configuration page.
::

## Running Stremify
Once you have configured Stremify you are now ready to run it by using the following command.
```sh
npm run start
```

Stremify should now be running on ``:3000``, however will be running without an SSL certificate which means you likely will not be able to use it in browsers. For information about how to achieve SSL refer to the next pages.