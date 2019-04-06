## Discoverable Types
Each plugin must have a class that extends **IPlugin**. If no implementation of **IPlugin** is found then the plugin will not be loaded regardless of how many discoverable types are present.

## Dependency Injection
Xcede provides access to the media server using constructor injection. See [Injectable Types](https://github.com/BlindBayStudio/Xcede.Wiki/wiki/Injectable-Types) for a description of the various components that can be accessed from a plugin. Any discoverable type must have a single public constructor. That constructor can request any injectable type and it will be provided by the media server.

example:

```C#
using Xcede.Common.Interfaces;
using Xcede.Common.Logging;

public class Plugin : IPlugin
{
    private readonly ILogger logger;

    public Plugin(ILogger logger)
    {
        this.logger = logger;
        this.DoStartup();
    }

    private void DoStartup()
    {
        this.logger.Info("beginning plugin startup");
    }
}
```

