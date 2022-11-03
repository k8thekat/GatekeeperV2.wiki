# AMP Settings


### <u>AMP Server Settings Commands</u>:
- `/server settings info (server)` - Displays information such as IP, Donator Only, Whitelist Open, Discord Role, Discord Chat/Console/Event Channels and Nicknames.
- `/server settings displayname (server, name)` - Sets the display name of the AMP Dedicated server in the Database.
    - **ATTENTION**: This is used and displayed when commands such as `/server status` and `/server list` are used in place of the Instance Name.
    - **TIP**: You can use the `display name` in place of any `server` paramater for commands.
- `/server settings description (server, description)` - Sets the description of the AMP Dedicated server in the Database.
    - **ATTENTION**: This is only used and displayed when commands such as `/server status` and `/server display`.
- `/server settings IP (server, IP)` - Sets the IP of the AMP Dedicated server in the Database.
    - **ATTENTION**: This is only used and displayed when commands such as `/server status` and `/server display`.
    - **TIP**: `IP` is what you want your players to use to connect to the server!
- `/server settings role (server, role)` - Sets the role of the AMP Dedicated Server in the Database.
    - **ATTENTION**: This is the Discord Role the bot will give the User when requesting whitelist on said AMP Dedicated Server.
    - **TIP**: `role` can be a Discord Role ID or Discord Role Name.
- `/server settings prefix (server, prefix)` - Set a prefix to be displayed on Chat messages IN-game from other servers.
    - **ATTENTION**: Any messages from Discord to a Server will be prefixed with `[DISCORD]`, otherwise if it comes from another AMP Server it will use the server's prefix.
- `/server settings avatar (server, url)` - Sets the Avatar Icon for the specified AMP Dedicated Server.
    - **TIP**: Supports `webp`, `jpeg`, `jpg`, `png`, or `gif` if it's animated. 
        - `url` Can be set to **None** so it displays the default/original Icon created.
- `/server settings broadcast (type)` - Sends a message to every online AMP Dedicated Server.
    - `type` Can be picked as a Prefix to your message when sending the message to the server.
- `/server settings hidden (flag)` - Hides or Shows the Servers Banners when using `/server display`