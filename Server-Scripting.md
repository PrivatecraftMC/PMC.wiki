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

 package main; 

 public class main extends JavaPlugin { 

	 public void onLoad() {} 
	
	 public void onDisable() {} 
	
	 public void onEnable() { 
		 this.getCommand("fly").setExecutor(this); //Something like that, Im not in ide this is plain text. 
	 } 
	
	 public boolean onCommand(CommandSender sender, Command cmd, String label, String[] args) 
	 { 
		 Player player = (Player) sender; 
		
		 if(cmd.getName().equalsIgnoreCase("fly")) 
		 { 
			 if (player.isFlying()) 
				 player.setAllowFlight(false); 
				 player.setFlying(false); 
			 else  
				 player.setAllowFlight(true); 
				 player.setFlying(true); 
		 } 
	
		 return false; 
	 } 

 } 

If you write it in my plugin in python it will look something like this:

 if player: 
	 if player.isFlying(): 
		 player.setAllowFlight(False) 
		 player.setFlying(False) 
	 else: 
		 player.setAllowFlight(True) 
		 player.setFlying(True) 

As you can see it's already easier and faster. Please note if you notice java uses _if (statement)_ and python uses _if statement:_ also notice in java true is true and false is false, in python true is True and false is False. This topic will be more, heavy covered with conversion logic in Syntax & Style.

### Syntax & Style
### Going forward
### Contact / Help