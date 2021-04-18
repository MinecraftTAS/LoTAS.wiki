# How does duping work in 1.8 - 1.12.2

Duping abuses a mechanic, where only the players inventory is being saved when pressing `Alt + F4`.
This means, that when picking up an Item from the floor, then pressing `Alt + F4`, the item on the floor will remain, so the Item in your inventory.

# How do I dupe with LoTAS

Duping in LoTAS work the exact same, except Save and Quit is replaced by `P` or `Save Items` and Alt + F4 is replaced by `O` or `Load Items`.

# What does the `Tracked Items Delay` on the right of the Ingame Menu do?

When dropping an Item to the floor, there is a cooldown in which you cannot pick up the Item. This is called Pickup Delay. When pressing `ESC` all Items around you will be listed in there. Originally we thought this needs to be there, because you can only Dupe fast when the Items are at 0 Ticks (pickupable)
But it looks like Minecraft does not save this when saving and quitting the World. We left the feature in because it might be useful for something else