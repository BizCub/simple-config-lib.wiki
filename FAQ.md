**Do players need to install the library?**
Install it when required by another mod. Some mods also offer optional SCL integration for an in-game settings screen. The library works with its default preferences. See [[Editor Settings]] to customize them.

**Can the library be added to modpacks?**
Yes. The library can be included in modpacks as long as a link to its original page is provided.

**Does the library conflict with other mods?**
If you encounter a compatibility issue, please report it on [GitHub](https://github.com/BizCub/simple-config-lib/issues) with the affected mods and their versions.

**Do I need to write different code for different versions and loaders?**
The configuration model is shared across loaders. Client screen registration depends on your loader and Minecraft version.

**Where do I report bugs and suggestions?**
Bugs and suggestions can be reported on GitHub.
Check the latest compatible release and search [GitHub Issues](https://github.com/BizCub/simple-config-lib/issues). Include reproduction steps, Minecraft and loader versions, SCL version, the affected mods and relevant log excerpts. Remove private information before sharing logs.

**Which file should I use?**
Choose a [file on Modrinth](https://modrinth.com/mod/simple-config-lib/versions) that matches your Minecraft version, loader and the requirements of the dependent mod. Fabric requires Fabric API.

**Why is a setting greyed out or missing?**
A mod can conditionally disable or hide an option. Check related toggles first. If the entire screen is read-only, check the configuration side and server permissions in [[Networking]].

**Why did my changes disappear?**
**Cancel** can undo a local preview. A server can also supply its own Common settings for the duration of a connection. Click **Done** and wait for saving to finish. If saving fails, keep the editor open while you check permissions and logs.
