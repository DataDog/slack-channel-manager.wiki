To start using the bot, go to the _Apps_ section in the sidebar of your Slack client, click on the **⊕** button, and open the "Channel Manager" bot.

### Authorization

You must be an authorized user to interact with the bot. To get authorization, you must be added into the app's authorization private channel. Otherwise, you will see a message that looks like this:

![Unauthorized](https://user-images.githubusercontent.com/2187906/46693956-56d5e400-cbd9-11e8-84b2-4846374018f8.png)

### Requesting a channel for a user

To request a private channel for a specific user, type `help` in the IM window for the Channel Manager app, then click the **Request a private channel** button:

![Request a private channel](https://user-images.githubusercontent.com/2187906/46694330-77eb0480-cbda-11e8-8ee2-f480160e423d.png)

Fill out the dialog that pops up and submit the form.

<img src="https://user-images.githubusercontent.com/2187906/46694578-432b7d00-cbdb-11e8-8290-f2dfd18a4a4f.png" alt="Request channel form" width=400 />

You should be added to a new private channel created by the Channel Manager bot user, along with the user you invited.

### Getting a list of active managed private channels

Getting a list of active managed channels is useful to see who is using the bot and which non-admin users are participating in private channels. It also allows you to manually join and archive private channels made by others. To get a list of all active managed private channels, either type `list` or click the **List active private channels** button in the `help` menu. You will see a paginated list of channels where you can perform actions on each one or navigate the pages using the **Next Page** and **Prev Page** buttons.

<img src="https://user-images.githubusercontent.com/2187906/46695787-77546d00-cbde-11e8-933f-92a3e8360cae.png" alt="List active private channels" width=500 />

You can also supply a set of space separated keywords to the `list` command to run a search against the **channel names** and **organizations** in the managed database.

<img src="https://user-images.githubusercontent.com/2187906/46696302-de265600-cbdf-11e8-90af-0262d9e1bac9.png" alt="Channel list query" width=500 />

### Turning an unmanaged (manually created) private channel into a managed one

When first installing the app to a workspace, you might want the Channel Manager to start managing private channels that were manually created before the app's existence. To do so, invite the Channel Manager *role account* (the Slack user account that installed the app to the workspace, **NOT** the bot user) to the private channel. Naturally, if you want the Channel Manager to stop managing a channel, simply kick them from the channel.

<img src="https://user-images.githubusercontent.com/2187906/46701109-a5d94480-cbec-11e8-93ef-8684c3547ab3.png" alt="Manage manually created channel" width=700 />

### Automatically expiring managed private channels

Accumulating a lot of active private channels in a public Slack workspace can lead to headaches for workspace administrators. Thus, every managed channel has an expiry date after which the Channel Manager will automatically archive the channel. A week before auto-expiry, the Channel Manager will notify all members of the channel with an auto-expiry warning. This warning allows users to extend the channel's lifetime by a week if desired.

![Channel auto-expiry](https://user-images.githubusercontent.com/2187906/46701517-f309e600-cbed-11e8-8489-0ca884792959.png)

### Unarchive a channel

You use the command `list_archived [search term]` to list archived private channels that contain the search term and restore the channel.