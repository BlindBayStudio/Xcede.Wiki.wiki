## Discoverable Types
Each plugin must have a class that extends _IPlugin_.

## Dependency Injection
Xcede provides access to the media server using constructor injection. See injectable types for a description of the various components that can be accessed from a plugin. Any discoverable type must have a single public constructor. That constructor can request any injectable type and it will be provided from the media server.

example:
`class Plugin : IPlugin`
`{`
    `private readonly ILogger logger;`

    `public Plugin()`
    `{`
        `this.logger = logger;`
    `}`
`}`

