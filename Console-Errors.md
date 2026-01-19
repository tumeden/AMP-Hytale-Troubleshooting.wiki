

***

- `error fetching manifest: could not get signed URL for manifest: could not get signed URL: Get "https://account-data.hytale.com/game-assets/version/release.json": context deadline exceeded
Download failed from the Hytale CDN. This is a fault with the CDN, not AMP. Aborting`

You need to reauthenticate your server

***
- `error fetching server manifest: could not get signed URL for manifest: could not get signed URL: HTTP status: 403 Forbidden
2026/01/18 18:07:48 error fetching manifest: could not get signed URL for manifest: could not get signed URL: HTTP status: 403 Forbidden
Download failed from the Hytale CDN. This is a fault with the CDN or the download, not AMP. Aborting`

Either you don't own a copy of Hytale, or something messed up where Hytale thinks you're at your session limit. - If this is the case, the only known workaround is to [Login to the Hytale website](https://accounts.hytale.com/settings), and under settings click **End Sessions** - This will log you out/unauthenticate every server and game client you've logged into/authenticated with and should allow you to then restart your server/re-auth without this error.

***

- `This task could not be completed:  Running Update Tasks -- State: 3. /bin/bash failed with exit code 1`  

The Hytale CDN is down, or your connection to it is being blocked.   (Make sure you're not running a DNS adblocker which is blocking the connection here, ex; Pihole/Adguard Home)

***
- `This task could not be completed:  Running Update Tasks -- State: 3. /bin/bash failed with exit code 1`  
If exit code 1 with this error:
> error fetching manifest: could not get signed URL for manifest: could not get signed URL: Get "https://account-data.hytale.com/game-assets/version/release.json": oauth2: "invalid_grant" "The provided authorization grant (e.g., authorization code, resource owner credentials) or refresh token is invalid, expired, revoked, does not match the redirection URI used in the authorization request, or was issued to another client. The refresh token is malformed or not valid."
Download failed from the Hytale CDN. This is a fault with the CDN or the download, not AMP. Aborting

If you have the above error you need to delete the .hytale-downloader-credentials.json
- Located in Main Menu -> File Manager -> Hytale01 (or whichever name) -> hytale folder -> .hytale-downloader-credentials.json

After deleting this file, you should be able to restart your server and it will ask you to reauthenticate during the update process.

***


- `This task could not be completed:  Running Update Tasks -- State: 3.   /bin/bash failed with exit code 10`

It's likely that your instance is out of date - Try Updating the **Instance** for hytale  (do not confuse this as updating the server)

***


- `This task could not be completed:  Running Update Tasks -- State: 3.`  (with no exit code)

It's likely that you're on an older version of AMP and need to [update](https://discourse.cubecoders.com/t/how-to-update-amp-to-the-latest-version/2297) to the latest version.  


***
![alt](https://i.imgur.com/qYKZmvy.png)



> Note: that these are not all guaranteed to be fixes,  These were observations made by myself while troubleshooting other AMP users.  
This is not official documentation. 