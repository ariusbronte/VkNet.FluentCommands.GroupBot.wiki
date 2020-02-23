# Basic usage
``` C#
commands.ConfigureGroupLongPoll(0000000U);
```

# Extended
``` C#
commands.ConfigureGroupLongPoll(new GroupLongPollConfiguration
{
    GroupId = 0000000U,
    Wait = 25
});
```