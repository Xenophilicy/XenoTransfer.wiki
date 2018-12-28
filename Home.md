# Thanks for downloading XenoTransfer by **Xenophilicy**!

## What is XenoTransfer?
**XenoTransfer** is a PocketMine plugin that uses [FormAPI by jojoe77777](https://github.com/jojoe77777/FormAPI) to easily and seamlessly display your servers in a list. The user can click one of the server names and be directly transferred there based on what you setup in the _config.yml_ file.
***
## XenoTransfer Details
* **API:** 3.5.0+
* **Version:** 2.7.3
* **Basic Description:** Lets you transfer between your server network with forms!
* _Easy to edit config file_
* _Simple code for editing and debugging_
* Use the command: _/servers_ to get to the form list!
* Use the command: _/xenotransfer_ to get info about the plugin!
***
## Config File
```php
# MADE BY:
#  __    __                                          __        __  __  __                     
# /  |  /  |                                        /  |      /  |/  |/  |                    
# $$ |  $$ |  ______   _______    ______    ______  $$ |____  $$/ $$ |$$/   _______  __    __ 
# $$  \/$$/  /      \ /       \  /      \  /      \ $$      \ /  |$$ |/  | /       |/  |  /  |
#  $$  $$<  /$$$$$$  |$$$$$$$  |/$$$$$$  |/$$$$$$  |$$$$$$$  |$$ |$$ |$$ |/$$$$$$$/ $$ |  $$ |
#   $$$$  \ $$    $$ |$$ |  $$ |$$ |  $$ |$$ |  $$ |$$ |  $$ |$$ |$$ |$$ |$$ |      $$ |  $$ |
#  $$ /$$  |$$$$$$$$/ $$ |  $$ |$$ \__$$ |$$ |__$$ |$$ |  $$ |$$ |$$ |$$ |$$ \_____ $$ \__$$ |
# $$ |  $$ |$$       |$$ |  $$ |$$    $$/ $$    $$/ $$ |  $$ |$$ |$$ |$$ |$$       |$$    $$ |
# $$/   $$/  $$$$$$$/ $$/   $$/  $$$$$$/  $$$$$$$/  $$/   $$/ $$/ $$/ $$/  $$$$$$$/  $$$$$$$ |
#                                         $$ |                                      /  \__$$ |
#                                         $$ |                                      $$    $$/ 
#                                         $$/                                        $$$$$$/       
# EDITED BY:
#
#            /$$   /$$                                        
#           | $$  /$$/                                        
#   /$$$$$$ | $$ /$$/   /$$$$$$  /$$$$$$$$  /$$$$$$  /$$$$$$$ 
#  /$$__  $$| $$$$$/   /$$__  $$|____ /$$/ |____  $$| $$__  $$
# | $$  \ $$| $$  $$  | $$  \ $$   /$$$$/   /$$$$$$$| $$  \ $$
# | $$  | $$| $$\  $$ | $$  | $$  /$$__/   /$$__  $$| $$  | $$
# |  $$$$$$/| $$ \  $$|  $$$$$$$ /$$$$$$$$|  $$$$$$$| $$  | $$
#  \______/ |__/  \__/ \____  $$|________/ \_______/|__/  |__/
#                           | $$                              
#                           | $$                              
#                           |__/  


# Select whether the compass should be enabled
Compass-Hotbar: true

# Compass Name → Text that will show on the compass in the player's inventory!
Compass-Name: "§l§aServer Selector"

# This is the title of the server UI
UI-Title: "§9Server List"

# This is the message the will show under your title on the server UI
UI-Message: "§aChoose a server to transfer to!"

# You can set any server (but the first one) to false to disable them inside the UI!
# You can also use '§' on the labels to colorize your servers inside the UI!

Server-1:
  Label: "§6§lLobby Server" 
  IP: "xenoservers.ddns.net" 
  Port: "19132" 

Server-2:
  Label: "§2§lPrison Server" 
  IP: "xenoservers.ddns.net"
  Port: "19133" 

Server-3:
  Label: "§5§lCreative Server" 
  IP: "xenoservers.ddns.net"
  Port: "19134" 

Server-4:
  Label: "§4§lPvP Server" 
  IP: "xenoservers.ddns.net"
  Port: "19135" 

Server-5:
  Label: false
  IP: false
  Port: false
```
