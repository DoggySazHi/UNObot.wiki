# UNObot-Plugins

UNObot-Plugins is the main library to compile to.
If you're compiling using source code, add this to your `.csproj`:
```xml
<ItemGroup>
    <ProjectReference Include="<UNObot Directory>\src\UNObot.Plugins\UNObot.Plugins.csproj">
        <Private>false</Private>
        <ExcludeAssets>runtime</ExcludeAssets>
    </ProjectReference>
</ItemGroup>
```
A NuGet package has not been made yet.

## Available Attributes
Attribute | Description
--- | ---
`DisableDMsAttribute` | Mark that a command cannot be run in a private DM with the bot. A message will be shown instead.
`HelpAttribute` | Annotate a command with runtime help information. Will be used to propagate slash command descriptions.
`SlashCommandAttribute` | Similar to a CommandAttribute built into Discord.NET, this marks a method as both a normal command and a slash command.

Note that if a `SlashCommandAttribute` is used, these other attributes may be applicable.

Attribute | Description
--- | ---
`SlashCommandGroupAttribute` | Indicates that a subgroup should be nested under the previously created `SlashCommandAttribute`. Should be used alongside `SlashSubcommandAttribute` for a method.
`SlashSubcommandAttribute` | Indicates that the method is a subcommand of the base command (`SlashCommandAttribute`) or if defined, under a group (`SlashCommandGroupAttribute`).
`SlashCommandOptionAttribute` | Applied to the individual parameters of the method (similar to `RemainderAttribute` of Discord.NET), this attribute provides information about the parameter.