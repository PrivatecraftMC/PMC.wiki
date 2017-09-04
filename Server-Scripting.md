We don't traditionally use java for all our plugin's instead we use python. Python is easy to learn and operate, and fast. 

### Introduction 
You need to know Python. Python will make life easier. Here are some extremely helpful link's for this.
* [Tutorial's Point Python](https://www.tutorialspoint.com/python/index.htm)
* [Tutorial's Point Python 3](https://www.tutorialspoint.com/python3/index.htm)
* [Learn Python](https://www.learnpython.org/)
* [Python for beginners](https://www.python.org/about/gettingstarted/)
* [Python Documentation](https://docs.python.org/3/)
* [Python Crash Course](https://ehmatthes.github.io/pcc/cheatsheets/README.html)
    
After you get some basic skill's you should jump down to [Thing's to know](https://github.com/PirvatecraftMC/PMC/wiki/Server-Scripting#things-to-know)
### Thing's to know 
We still use the default spigot library but python version. What does this actually mean you ask? Well here is a very good example. [SPIGOT_JAVADOC](https://hub.spigotmc.org/javadocs/spigot/). Let assume you want to write a flying script. To do this java you would need to write a hole plugin and export it. The code from java would look something like this: 

_package main;_

_public class main extends JavaPlugin {_

	_public void onLoad() {}_
	
	_public void onDisable() {}_
	
	_public void onEnable() {_
		_this.getCommand("fly").setExecutor(this); //Something like that, Im not in ide this is plain text._
	_}_
	
	_public boolean onCommand(CommandSender sender, Command cmd, String label, String[] args)_
	_{_
		_Player player = (Player) sender;_
		
		_if(cmd.getName().equalsIgnoreCase("fly"))_
		_{_
			_if (player.isFlying())_
				_player.setAllowFlight(false);_
				_player.setFlying(false);_
			_else _
				_player.setAllowFlight(true);_
				_player.setFlying(true);_
		_}_
	
		_return false;_
	_}_

_}_

If you write it in my plugin in python it will look something like this:

_if player:_
	_if player.isFlying():_
		_player.setAllowFlight(False)_
		_player.setFlying(False)_
	_else:_
		_player.setAllowFlight(True)_
		_player.setFlying(True)_

As you can see it's already easier and faster. Please note if you notice java uses _if (statement)_ and python uses _if statement:_ also notice in java true is true and false is false, in python true is True and false is False. This topic will be more, heavy covered with conversion logic in Syntax & Style.

### Syntax & Style
### Going forward
### Contact / Help