### Fixed

- Playlists build again on Jellyfin and Emby, keep the order their builder returns, and are now actually deleted by `delete_playlist` and `delete_below_minimum`.
- Playlists on Silo now say that Silo does not support them instead of crashing.
- The `changes` webhook no longer fails for playlists and collections on Jellyfin, Emby and Silo.
