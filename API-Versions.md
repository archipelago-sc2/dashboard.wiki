# What is API version?
API version describes version of protocol between the Archipelago Client and the game map/mod data.
The data of given API version must be compatible with even the oldest released Client using the same API version.
This prevents older clients from downloading data they can't work with
# When to increment API version?
When a breaking change from latest release occurs, thus the data isn't compatible with the released client anymore.
## What is such breaking change?
- Changing structure of Client -> game messages or their meaning
- Moving an item between Client - game message groups (practically an instance of above)
- Nerfing a unit (or other item) and adding an item to compensate (requires touching APIX to APIY compat items for games generated before the change)
## What is not a breaking change?
- Adding an item as long as it doesn't fall into any of categories above

# How to bump the API version?
TODO