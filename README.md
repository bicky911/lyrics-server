# Lyrics Server

A small Express API that searches Genius for a song and returns the matching title, artist, lyric text, and source URL.

## Requirements

- Node.js
- A Genius API key, supplied as the `GENIUS_API_KEY` environment variable

## Run locally

1. Clone the repository and install dependencies:

   ```sh
   npm install
   ```

2. Set `GENIUS_API_KEY` in your process environment. Do not put a real key in source files or commit it to GitHub. For a deployed service, configure it in the hosting provider's environment settings.
3. Start the server:

   ```sh
   node server.js
   ```

The server listens on port `3000` by default and uses the `PORT` environment variable when provided.

## API

`GET /search?q=<song title>` searches Genius and returns JSON with `title`, `artist`, `lyrics`, and `url` fields. The query value should be URL-encoded. A matching song or lyrics page may not always be available.

Example:

```sh
curl "http://localhost:3000/search?q=Song%20Title"
```

## Credential safety

The API key is read from the environment, not stored in the repository. Local environment files and dependency folders are excluded by `.gitignore`. If a key has ever been committed publicly, revoke or rotate it with Genius; removing it from the latest source does not remove it from Git history.