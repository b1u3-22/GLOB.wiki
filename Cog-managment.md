# Cog managment
* To make things easier the bot is using cog managment system
* This means u can unload, load, and reload any module any time
* It also means you can add your own module or delete the built in

## Commands
* GLOB has 3 commands relating to *cog managment* 
* All three are included in the main bot file and thus cannot be deleted

### `.load {module name}`
* GLOB will try to load the module with specified name

### `.unload {module name}`
* If anything stopps working you can try to unload certain module and see if it fixed it
* Bot will unload module with the `module name` ad features from this module will not be usable

### `.reload {module name}`
* GLOB will try to unload and load specified module
* You can also provide `all` as module name and bot will load and unload all the modules

## How to add my own modules?
* Simply drop them into the `cogs` folder and load it with `.load`commands if you did this without shutting GLOB down
* Bot will automaticaly load the module on the next start up

## How to delete modules?
* Just delete the file in the `cogs` folder
* If you deleted file without restarting GLOB you should use the `.unload` command

## Making your own modules
* Every module has to be defined in a file with class that extends `commands.Cog`
    * Simple module named `myModule`
    * ```
         class myModule(commands.Cog):
             def __init__(self, bot):
      ```
* It also has to have a `setup()` function defined outside the class
    * This is crucial for the bot to load the cog and be able to recognize the defined commands
    * ```
        def setup(bot):
            bot.add_cog(myModule(bot))
      ```
* I strongly advice you to define function for getting prefixes
    * This is snipped from GLOBs code 
    * ```
        def get_prefix(bot, message):
            conn = sqlite.connect("data/internal.db")
            try:
                return conn.execute(f"SELECT * FROM prefixes WHERE guild_id = {message.guild.id}").fetchall()[0][2]
            except:
                conn.execute(f"INSERT INTO prefixes VALUES(NULL, ?, ?)", (message.guild.id, "."))
                conn.commit()
            return conn.execute(f"SELECT * FROM prefixes WHERE guild_id = {message.guild.id}").fetchall()[0][2]

            conn.close()
      ```