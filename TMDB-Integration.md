## TMDB Integration

JFMO can integrate with The Movie Database (TMDB) to add TMDB IDs to your media filenames, which helps Jellyfin match content more accurately.

### Setting up TMDB

1. Get an API key from [developers.themoviedb.org](https://developers.themoviedb.org)
2. Provide your API key in one of these ways:
   - Set the `TMDB_API_KEY` environment variable
   - Use the `--tmdb-api-key` command line option
   - Add it to your configuration file in the "tmdb" section

### How TMDB Integration Works

When processing media files, JFMO will:
1. Search TMDB for the movie or TV show title
2. If found, extract the TMDB ID and correct release year
3. If multiple matches are found, use interactive mode to let you choose
4. Add the TMDB ID to the filename in a format Jellyfin recognizes:
   - For movies: `Title (Year) [tmdbid-12345].mkv`
   - For series: `Series Name (Year) [tmdbid-67890]/Season 01/Series Name S01E01.mkv`