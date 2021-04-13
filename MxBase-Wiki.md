### **Welcome to MXBASE - WIKI**
_**¡MxBase tutorials will be posted on this page!**_

🎙️ | [[Discord](https://discord.gg/4K8aHayDsw)]

***
![a](https://cdn.discordapp.com/attachments/830548731115208806/830551240861417472/Sin_titulo-1.png)

_**¿You want to participate in the development of MxBase?**_

Send to Maxi#6000 to DM and talk about the dev (Only ES)

### _TUTORIALS - MXBASE - **ESSENTIALMODE / ES_EXTENDED**_

***

### _**1 - Starting Money**_

Go to the folder named "**essentialmode**" and open the folder "**server**" and open the file named "**util.lua**"

Go to the lines **11** and **12** they will find something that says like:

`['startingCash'] = GetConvar('es_startingCash', '0'),`

`['startingBank'] = GetConvar('es_startingBank', '0'),`

In the '0' change it for the money you want

***

### _**2 - Disable Default Hud**_

Go to the folder named "**es_extended**" open the file "**config.lua**" and put in **false** the line 10:

`Config.EnableHud = true` -- Change true to false

***

### _**3 - Disable Default Inventory**_

Go to the folder names "**es_extended**" open the folder "**client**" open the file named "**main.lua**" and delete the lines:

[479 to 490]

`-- Menu interactions [WIKI GITHUB MXBASE TUTORIAL]
Citizen.CreateThread(function()
	while true do

		Citizen.Wait(0)

		if IsControlJustReleased(0, Keys['F2']) and GetLastInputMethod(2) and not isDead and not ESX.UI.Menu.IsOpen('default', 'es_extended', 'inventory') then
			ESX.ShowInventory()
		end

	end
end)`
`

***
