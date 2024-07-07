# Achieving SSL
> This information **only** applies for locally hosted instances.

Stremify (when ran locally), by default does not use HTTPS to secure the connection *(because SSL certificates aren't issued for local IPs and local domains)*, this means that when you access Stremio Web, for example, the mixed content security policy in your browser will not allow Stremio Web to connect to your local server where the plugin is hosted as you will be trying to access insecure content from a secured site.

In order to circumvent this you can use one of the two workarounds below.

## SSL proxying via the [Stremify proxy addon](https://github.com/stremify/stremify-ssl-mirror)
> The proxy addon doesn't proxy the main page, so it is more suitable for v2.6.

Stremify offers a proxy addon that is meant to be ran on [PimpMyStremio](https://github.com/sungshon/PimpMyStremio/tree/master). It takes advantage of PimpMyStremio's SSL mirror feature and allows you to use it with the Stremify addon so that you can access Stremify from a browser or similar environment without exposing your instance to the web.

In order to get started you will need to download it from it's repo, either via ``git clone stremify/stremify-ssl-proxy`` or by downloading it as a zip from the [repository](https://github.com/stremify/stremify-ssl-mirror).

After that is done extract it if needed and install [PimpMyStremio](https://github.com/sungshon/PimpMyStremio/tree/master), if you have not already, after that move the entire folder with the addon files to one of the following directories, depending on what platform you are on:

- OSX: `~/Library/Preferences/PimpMyStremio/sideload/`
- Win: `C:\Users\[username]\AppData\PimpMyStremio\sideload\`
- Linux: `~/.local/share/PimpMyStremio/sideload/`

Once that is done, you can run PimpMyStremio and the addon will automatically start and appear under the "Sideloaded" tab. From there you can configure the host URL of your Stremify instance, as well as install the plugin or get it's link.

## Using a reverse proxy service :badge[v2.6, v2.7]
There are many reverse proxy services which will expose your instance and allow you to use it over a secured connection. We recommend [ngrok](https://ngrok.com), [Telebit](https://telebit.cloud) and [Cloudflare Tunnels](https://www.cloudflare.com/en-gb/products/tunnel/).