
With LunarBreakerAPI2, you can send Borders, Cooldowns, Notifications and more to players who are running the CheatBreaker Client and Lunar Client.

***

**Table of Contents:**
* [Borders](#borders)

***

## Borders
The CheatBreaker Client and Lunar Client allow the server to send borders. Borders allow players to see a region of where they are meant to be.

### Creating Borders
To create a border you use `new Border(String id, String world, boolean cancelsExit, boolean canShrinkExpand, int color, double minX, double minZ, double maxX, double maxZ)`

### Sending Borders
To send a client a border you use `LunarBreakerAPI.getInstance().getBorderHandler().sendBorder(Player player, Border border)`

### Updating a Border
To update an existing border you use `LunarBreakerAPI.getInstance().getBorderHandler().updateBorder(Player player, String id, double minX, double minZ, double maxX, double maxZ)`

### Removing a Border
To remove an existing border you use `LunarBreakerAPI.getInstance().removeHologram(Player player, String id)`