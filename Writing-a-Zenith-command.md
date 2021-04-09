# Writing a Zenith command
Commands in Zenith are children of Bukkit's own commands, meaning that Zenith commands and Bukkit commands are very similar, and even interchangeable in some cases, but have some notable benefits over the latter.

Zenith command constructors take 1-2 arguments: `<command label>, <OPTIONAL command aliases>`<p>
The label is what the command will be called from. (Ex. `/<label> args...`)
```
class MyCommand extends ZenithCommand
{
   Mycommand()
   {
      super("testcommand", Arrays.asList("testcmd"));
   }

   public boolean execute(CommandSender sender, String commandLabel, String[] args)
   {
      // This is run when your command is executed
   }
}
```

**Adding a command description**<p>
Adding a command description entry provides Zenith with both suggested usage, and a summary of the command's effects. In a command's constructor, call `ZenithCommand#linkCommandDescription()`.

This method takes 2-3 arguments: `<command usage>, <description>, <OPTIONAL access type>`.

If you specify the third argument, which takes an enum called `AccountType`, the command will be hidden from users in the help list unless the user has the requisite access level.

**Getting a command's description**<p>
To get a command's summary after the command has been executed, use `ZenithCore#getModuleByName("Your module").getCommands()` to get a list of commands associated with your module, and then use that to find your command. Then, call `getCommandDescriptions()` to get a full list (in `Map<String, String>` format) of the descriptions you have entered.

# Permissions and account authorization
Instead of the common command permission scheme, users can create secure accounts with different permission levels.
- User: Default access level
- Admin: Privileged access level
- Superadmin: Console access level

Users can create accounts whenever they wish, but admin and superadmin accounts must be approved by an admin, superadmin, or console before they can be used.

To check a user's privilege in a the context of a command, call `ZenithCommand#checkAuthorization()`, which takes two arguments: the command sender, and the minimum account type allowed to access this command, which will return true if the user is authorized for the command, and false if they aren't. Users will receive feedback if they are not authorized, telling them why.

Console users will always be authorized to use all commands.