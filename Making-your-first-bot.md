## Making your first bot

Let's start off by writing some basic code to connect your bot to Discord's servers.

```cs
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using DSharpPlus;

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
```

`Using DSharpPlus;`: You need to add a reference to the library you are using.

`DiscordClient client = new DiscordClient(){ ... }`: Define a new DiscordClient.

`Token = "YOUR TOKEN"`: This is where your token goes. Without this you wouldn't be able to make any api calls.

`TokenType = TokenType.Bot`: You will probably be developing on a Bot account, so your token type is a bot token.

`DiscordBranch = Branch.Canary`: We will be working on the Canary branch, to make use of all cool new stuff Discord adds.

`LogLevel = LogLevel.Debug`: This is the default log level for the DebugLogger.

`UseInternalLogHandler = true`: This will log all internal messages to your console.

`AutoReconnect = true`: This will auto-reconnect your bot if the connection gets closed.

`await client.Connect();`: Asynchronously connect to Discord's servers.

`Console.ReadLine();`: Make sure the console doesn't close.


This is the basic code you need to connect to Discord's servers.