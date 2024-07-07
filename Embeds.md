Embeds are the actual file hosts, they often have certain restrictions put in place, see below for more information:

| Embed/Server Name     | Limitations                                   |
|-----------------------|-----------------------------------------------|
| Streamtape            | Same-IP                                       |
| Dropload              | Same-IP, usage while on VPN may be restricted |
| Uqload                | Requires additional headers, same-ip          |
| Voe                   | Same-IP                                       |
| Supervideo            | None                                          |
| Dramacool / streamvid | None                                          |
| Smashystream          | Requires additional headers sometimes         |

Terminology:
- Additional headers required - this means Stremio needs to pass additional arguments with the request, this makes the stream not be available on certain instances of Stremio such as the web one.
- Same-IP - the stream is locked to the IP which the server is on, this means remote instances (for example), will return a non-functioning link as the IP trying to stream it will be different than the one that requested it.