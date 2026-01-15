# So,  you're here because you have to reauthenticate every restart?


It's likely that your Hytale instance is no longer (or was never set to)  keep your authentication code persistent.

1. Manage your hytale instace
1. Open console, and input `/auth persistence Encrypted`

This will allow your instance to hold this authentication information between restarts and updates.


Note: That there _are_ some rare ocassions that this stop working inbetween updates in the future.  You may need to simply reapply these steps again.