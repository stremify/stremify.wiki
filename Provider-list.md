Providers are the actual sites that link to the media (embed).

Providers are grouped into two types:
- Resolvers - resolvers are providers that resolve from a TMDB/IMDB ID or other ID if specified.
- Catalog Resolver - catalog resolvers are providers that cannot directly be linked to an IMDB or TMDB ID, this means Stremify instead provides a catalog with metadata for them to make sure there are no incompatibility issues. Note that catalogs currently are search-only.

| Provider      | Language     | Provider Type                      | Media Types    | Embeds Supported                 |
|---------------|--------------|------------------------------------|----------------|----------------------------------|
| Kinokiste     | DE           | Resolver                           | Series         | Dropload, Supervideo             |
| Meinecloud    | DE           | Resolver                           | Movies         | Dropload, Supervideo, Streamtape |
| frembed       | FR           | Resolver                           | Series, Movies | Voe, Uqload                      |
| Eurostreaming | IT           | Resolver                           | Series         | Dropload, Supervideo             |
| GuardaHD      | IT           | Resolver                           | Movies         | Dropload, Supervideo, Streamtape |
| Verhdlink     | ES           | Resolver                           | Movies         | Dropload, Supervideo, Streamtape |
| Cinehdplus    | ES           | Resolver                           | Series         | Dropload, Supervideo             |
| Smashystream  | TR, HI, ORG. | Resolver                           | Movies, Series | Various (Smashystream)           |
| Dramacool     | ORG.         | Catalog Resolver, Resolver         | Movies, Series | Various (Streamvid)              |
| Gogoanime     | ORG.         | Catalog Resolver, Resolver (Kitsu) | Movies, Series | Various                          |