An exchange provides one `PUB` and one `REP` socket. These are bound on static addresses.

# PUB

Periodically publishes the latest exchange data with the following frames:

1. currency codes
2. module id
3. json
   * timestamp
   * rates[]

# REP