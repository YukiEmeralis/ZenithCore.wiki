# Writing a Zenith module
To write a new module, your module class must extend ZenithModule.
```
class MyModule extends ZenithModule
{

}
```

From there, create a _blank_ constructor, fill in the superclass parameters, and create two methods: `onEnable()` and `onDisable()`. Your IDE should do this for you.

ZenithModules can take one of two sets of parameters:<p>
Set 1: `<name>, <module version>, <loading priority>`<p>
Set 2: `<name>, <module version>, <loading priority>, <module description>, <module icon>`
```
class MyModule extends ZenithModule 
{
   MyModule() 
   {
      super("My new module", "1.0", 999);
   }

   @Override
   public void onEnable() 
   {

   }

   @Override
   public void onDisable() 
   {

   }
}
```
The priority argument changes the order that modules will be loaded in. The lower the priority number, the earlier the module will be loaded. For example, a module with priority 12 will be loaded before a module with priority 13.

And that's it! Your module is set up. 
## Module utilities
All modules come with a couple of basic utilities.

**ZenithModule#setDetails()**
- Set a module's details, such as developer information, how old the module is, and what family it belongs to.
- Takes 3 arguments: `<developer name>, <since version>, <module family name>`

**ZenithModule#addCommand()**
- Adds a command to a module. Added commands will be registered on startup, no need to worry about silly `plugin.yml` files. See "[Writing a Zenith command](https://github.com/YukiEmeralis/ZenithCore/wiki/Writing-a-Zenith-command)" for details.
- Takes 1 argument: '<command>`

**ZenithModule#addEvent()**
- Adds an event listener to a module. Added listeners will be registered on startup without any further input. Write listeners the same way you'd write any other Bukkit listener.
- Takes 1 argument: `<Bukkit listener>`
