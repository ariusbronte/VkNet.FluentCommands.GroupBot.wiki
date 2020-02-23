# Basic usage
``` C#
await commands.InitBotAsync("very big token group");
```

# Extended
``` C#
await commands.InitBotAsync(new ApiAuthParams
{
    AccessToken = "very big token group"
});
```