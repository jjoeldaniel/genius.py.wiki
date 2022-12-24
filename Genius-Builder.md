## Constructor

```python
GeniusBuilder(self, client_id, client_secret, client_access_token)
```

## Fields

| Field | Description |
|--------| -----------|
| `client_id` | Genius API client ID |
| `client_secret` | Genius API client secret |
| `client_access_token` | Genius API client access token |

## Functions

| Function | Description |
|--------| -----------|
| `search_by_id(self, track_id)` | Returns a Track object with the given track ID |
| `search(self, query)` | Returns a list of Track objects with the given query |
| `search_artist(self, artist_id)` | Returns an Artist object with the given artist ID |