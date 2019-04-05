## IPlugin
The **IPlugin** interface signals to _Xcede Media Server_ that the assembly is a plugin. Logic required to get the plugin up and running may be performed in the **IPlugin** implementations constructor but for any long-running tasks an **IScheduledTask** should be considered.

**Note: If the assembly does not provide a concrete implementation of this interface it will be ignored regardless of what other discoverable types are implemented.**

## IScheduledTask
An **IScheduledTask** provides a means for plugins to perform tasks at various intervals. 

## IScraper
An **IScraper** is used to acquire data from an external source and update the local medias info.

