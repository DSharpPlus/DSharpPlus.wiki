## Making your first bot

### Step 1: Create the application

We begin the adventure by creating an application and bot user for your bot.

1. Go to [my applications](https://discordapp.com/developers/applications/me) page on Discord Developer portal.
2. Press the [**new app** button](http://i.imgur.com/IVsPyNw.png).
3. [**New app** page](http://i.imgur.com/3mrEG9x.png) will open. Enter your bot's name in the **app name** field (1), and its description in the **description** field (2).
   * You can optionally give it an avatar by pressing on the **avatar** button (3).
4. When you're done, press the [**create app** button](http://i.imgur.com/ur3HFng.png).
5. When the app is created, press the [**create bot user** button](http://i.imgur.com/b69CHy7.png).
6. Once this is done, you will need to copy the **bot's token**. Under **app bot user**, there's a **token** field, press [**click to reveal**](http://i.imgur.com/00b4Nt8.png) and copy [**the resulting value**](http://i.imgur.com/Lt2uhcN.png).
7. Save the token somewhere safe. You will need it later.

### Step 2: Setting up your project.

Ok. So we have a bot application created, but it does nothing. Let's change this.

1. Open your IDE of choice. In here, we'll be using Visual Studio 2017.
2. [Create a new project](http://i.imgur.com/OSsP7mE.png). Make sure it's a [**Console App (.NET Framework)**](http://i.imgur.com/AfTQimU.png) project. Name it whatever you want.
3. On the right side, there should be [**Solution Explorer** pane](http://i.imgur.com/AycWl6p.png). Right-click your project, and select [**Manage NuGet packages**](http://i.imgur.com/3lPMSWW.png).
4. A [new tab](http://i.imgur.com/uIGz4MB.png) will open in your project. If it's not selected, click on **Browser** (1), check **Include prerelase** (2), and search for `dsharpplus` (3).
5. Select the result, and press [**Install**](http://i.imgur.com/bjW4Ant.png).
6. Now, once this is done, go to [**Installed**](http://i.imgur.com/bWJifiz.png) (1), clear the search box (2), select `Baseclass.Contrib.Nuget.Output`, and on the right, select `2.2.0-xbuild02` version (3), and press **Update** (4).
   * *Note*: this is optional if these packages are already at these or newer versions.
7. Repeat this `libsodium-net`, but install version `0.10.0`.
8. Now, our project is ready to begin. Close the NuGet tab, and go back to your project.

### Step 3: Basic bot, connecting to Discord

Now that our project is set up, we can begin coding. In the [generated file](http://i.imgur.com/94FPUA0.png), you will quickly notice a couple things:

1. `using` section.
2. `Main` method.

Here's what we need to do:

1. Add `using DSharpPlus to the 1st section.
2. Add a new method, `public static async Task Run()` under the `Main` method.
3. Add the following code to 2nd section: `Run().GetAwaiter().GetResult()`
4. Add the following code to the `Run` method:
   ```cs
	var discord = new DiscordClient(new DiscordConfig
	{
		AutoReconnect = true,
		DiscordBranch = Branch.Stable,
		LargeThreshold = 250,
		LogLevel = LogLevel.Unnecessary,
		Token = "insert your token here",
		TokenType = TokenType.Bot,
		UseInternalLogHandler = false
	});

	await discord.Connect();

	await Task.Delay(-1);
	}
   ```
5. Replace `insert your token here` with the token you saved in Step 1.
6. Press [**Start**](http://i.imgur.com/VkclYlr.png).
7. Congratulations. Your bot is now running, although it really does nothing. Now you need to add it to the server. Every time you run it, you should see it come online.

### Step 4: Adding the bot to your server

1. Go back to your app page, and copy your bot's [**client ID**](http://i.imgur.com/NuAPpoY.png).
2. Go to `https://discordapp.com/oauth2/authorize?client_id=your_app_id_here&scope=bot&permissions=0`. Replace `your_app_id_here` with the **client ID** you copied.
3. On the [page](http://i.imgur.com/QeH0o5S.png), select **your server** (1), and press **authorize** (2).
4. [Done](http://i.imgur.com/LF1gpm2.png)! You can now run the bot!

### 2.A Adding events

Now we've succesfully connected to Discord's servers, but our bot doesn't do anything! Of course it doesn't, you will have to program it to respond to specific actions. These actions are called [events](https://msdn.microsoft.com/en-us/library/awbftdfh.aspx).

For this example, we will use the `MessageCreated` event, which gets triggered if a user creates a message.

Now right under your `DiscordClient client = new DiscordClient(){ ... };` add the following:
```cs
client.MessageReceived += (sender, e) => {

};
```

This is the `MessageReceived` event. The `e` are our event arguments. We need those. Just ignore the `sender`. Cool kids dont use that :^).

Inside of our `MessageReceived` event we can do all kinds of cool stuff. For this example we'll just respond to a simple `!ping` command. Add the following code inside of your `MessageReceived` event.
```cs
if(e.Message.Content == "!ping"){

}
```

This is our if-statement, checking whether the message we received is actually `!ping`.

Now for our last step, add one of the following lines inside of your if-statement. They all send a message, but are just different methods to do so.

`e.Message.Respond("pong!");`

`e.Channel.SendMessage("pong!");`

`client.SendMessage(e.Channel, "pong!");`

Now if we start our bot, it should respond with `pong!` if you send `!ping`.

### 2.B Adding commands using the Command handler
What we just did was writing a command using events. It's pretty cool, but there's an easier way.

First off, add the following to your code, to enable the command handler.

This to the top of your code:

`using DSharpPlus.Commands;`

And this right under your `DiscordClient client = new DiscordClient(){ ... };`:
```cs
client.UseCommands(new CommandConfig()
{
     Prefix = '!',
     SelfBot = false
});
```

This should enable the command handler. Now let's add a command. Add the following to your code:

```cs
client.AddCommand("pong", async (x) =>
{
     await x.Message.Respond("ping!");
});
```

Now if you connect your bot again, you should be able to send `!pong`, making your bot respond with `ping!`