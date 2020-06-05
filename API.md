The NOPE plugin is modular, you can get a reference of the NOPE plugin as follows:

**You can access the Javadocs [here](http://docs.msws.xyz).**

`NOPE nope = (NOPE) Bukkit.getPluginManager().getPlugin("NOPE");`

You can get a specific module using `nope.getModule(Module)`. A basic usage of the API would could be:
```java
NOPE nope = (NOPE) Bukkit.getPluginManager().getPlugin("NOPE");

ActionGroup group = new ActionGroup();
group.add(new VLActionCheck(nope, "vl>500"));
group.add(new BanAction(nope, -1, "Custom Ban Reason"));

nope.getModule(ActionManager.class).addAction("Default", group);
```

Note that NOPE contains a few custom events. More are likely to be added in the future.

* PlayerFlagEvent
* PlayerOptionChangeEvent
* AnimationEndEvent
* AnimationStartEvent
* OptionChangeEvent