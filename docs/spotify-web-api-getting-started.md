---
title: Spotify Web API: Getting Started
permalink: /docs/spotify-web-api-getting-started/
---

# Spotify Web API: Getting Started

This guide shows how to request an app access token with Spotify's Client Credentials flow and use it to fetch a public artist profile.

You need a Spotify account, an app created in the [Spotify Developer Dashboard](https://developer.spotify.com/dashboard), and `curl`. The app owner must have a Spotify Premium account.

## 1. Create an app and save its credentials

Create an app in the Developer Dashboard. Set its redirect URI to `http://127.0.0.1:3000/callback`, accept the applicable terms, and save it. In the app settings, copy the Client ID and reveal the Client Secret.

Set both values in your shell:

```sh
export CLIENT_ID="your-client-id"
export CLIENT_SECRET="your-client-secret"
```

Keep the Client Secret private. Do not commit it or put it in browser-side code.

## 2. Request an access token

Exchange the app credentials for a token:

```sh
curl -X POST "https://accounts.spotify.com/api/token" \
  -u "$CLIENT_ID:$CLIENT_SECRET" \
  -d "grant_type=client_credentials"
```

Copy the `access_token` value from the JSON response and make it available to `curl`:

```sh
export ACCESS_TOKEN="your-access-token"
```

The token expires after one hour.

## 3. Fetch an artist

Pass the token as a Bearer token in the request header:

```sh
curl "https://api.spotify.com/v1/artists/4Z8W4fKeB5YxbusRsdQVPb" \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

A successful response contains the artist's catalog data as JSON. This flow is for public data; accessing a user's profile or other user data requires a user-authorization flow.

## Further reading

- [Spotify Web API authorization](https://developer.spotify.com/personal/documentation/web-api/concepts/authorization.md)
- [Authorize users from a server](https://developer.spotify.com/personal/documentation/web-api/tutorials/user-authorization.md)
- [Web API reference](https://developer.spotify.com/personal/documentation/web-api/reference)
- [Original Getting Started page](https://developer.spotify.com/personal/documentation/web-api/tutorials/getting-started)
