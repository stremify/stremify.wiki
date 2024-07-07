You can configure Stremify via environmental variables which are set in the ``.env`` file or in the environmental variable tab of whatever provider you choose to host via. Refer to the table below for the values and their description:

| Name                        | Accepted values          | Default value | Description                                                                           |
|-----------------------------|--------------------------|---------------|---------------------------------------------------------------------------------------|
| ``TMDB_API_KEY``            | TMDB API keys            | None          | Your TMDB API key.                                                                    |
| ``scrape_built_in``         | ``true/false``           | ``true``      | Defines whether built-in providers will be scraped.                                   |
| ``scrape_custom_providers`` | ``true/false``           | ``true``      | Defines whether non-provider package providers will be scraped                        |
| ``disable_same_ip_embeds``  | ``true/false``           | ``false``     | Disables IP-restricted hosts.                                                         |
| ``disable_websocket_proxy`` | ``true/false``           | ``true``      | Disables the websocket proxy.                                                         |
| ``provider_timeout``        | ``int``                  | ``10000``     | Defines at what point scraping will be stopped of each provider, takes a value in ms. |
| ``cache``                   | ``true/false``           | ``true``      | Enables caching.                                                                      |
| ``cache_time``              | ``int``                  | ``10800``     | Sets the amount of time cache will be stored for, defaults to 10800 seconds (3 hrs).  |
| ``disabled_providers``      | ``comma-separated list`` | ``null``      | Disables certain providers based off of their .env variables.                         |

**IMPORTANT:** The TMDB_API_KEY variable currently requires the TMDB API KEY, not the API Read Access Token. Information on how to obtain the token can be found [here](https://docs.sudo-flix.lol/client/tmdb).