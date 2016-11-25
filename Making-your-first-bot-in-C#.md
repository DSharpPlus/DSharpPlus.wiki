## Making your first bot

### 1.A Creating a bot
To create a bot, go to [this](https://discordapp.com/developers/applications/me) page and click `new application`. For `App name`, enter your bot's username. For `App icon`, upload your bot's profile avatar. Now you will be redirected to a new page. Click the cool `Create Bot User` button you see at the right side of the page. Copy the `Token` and save it somewhere you can find it back, we need it later on. Copy the `Client ID`, and add your Client ID to this URL: 

`https://discordapp.com/oauth2/authorize?client_id=YOURCLIENTIDHERE&scope=bot&permissions=0`

Now on this page select your guild and make your bot join.

### 1.B Connecting
Let's start off by writing some basic code to connect your bot to Discord's servers.

```cs
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using DSharpPlus;

namespace YourNamespace
{
	
	class Program
	{
		
		static void Main(string[] args) => new Program().Run(args).GetAwaiter().GetResult();

		public async Task Run(string[] args)
		{
			DiscordClient client = new DiscordClient(new DiscordConfig()
			{
				Token = "YOUR TOKEN",
				TokenType = TokenType.Bot,
				DiscordBranch = Branch.Canary,
				LogLevel = LogLevel.Debug,
				UseInternalLogHandler = true,
				AutoReconnect = true
			});
		
			await client.Connect();
			Console.ReadLine();
		}
		
	}
	
}
```

`Using DSharpPlus;`: You need to add a reference to the library you are using.

`DiscordClient client = new DiscordClient(){ ... }`: Define a new DiscordClient.

`Token = "YOUR TOKEN"`: This is where your token goes. Copy the token you saved into this string.

`TokenType = TokenType.Bot`: You will probably be developing on a Bot account, so your token type is a bot token.

`DiscordBranch = Branch.Stable`: We will be working on the Stable branch, to make use of all cool new stuff Discord adds, switch this to `PTB` or `Canary`.

`LogLevel = LogLevel.Debug`: This is the default log level for the DebugLogger.

`UseInternalLogHandler = true`: This will log all internal messages to your console.

`AutoReconnect = true`: This will auto-reconnect your bot if the connection gets closed.

`await client.Connect();`: Asynchronously connect to Discord's servers.

`Console.ReadLine();`: Make sure the console doesn't close.


This is the basic code you need to connect to Discord's servers.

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