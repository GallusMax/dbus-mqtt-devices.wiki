This is about integrating the Hoymiles Module Inverter as pvinverter Instances. There are ESPxx Controller Projects publishing current values on mqtt. No question each of them feeds its own bunch of topics. I found the Ahoy DTU solution convincing. Its comes with a web installer which supports several ESP boards.
* [Ahoy DTU Web Installer](https://ahoydtu.de/web_install/)


Here I will describe how to mangle these publications in order to feed into victron pvinverter topics. Spoiler: NodeRed is your friend.

There are two steps to be done.
1. Registering with the service sends the available PV inverters. From the returned portalId and deviceInstance the update topics are generated. e.g. "W/<portalId>/pvinverter/<deviceInstance>/Power"

2. Incoming updates from the AhoyDTU are just converted and sent to the registered device. The value only shows up, if it is associated to one of the phases (L1 here)(!)
A list of topics ist mentioned in the dbus-mqtt-devices manual.

AhoyDTU topic |   | Victron, prefix: W/portalId/pvinverter/deviceInstance |  |  
-- | -- | -- | -- | --
inverter/MC1/ch0/YieldDay |   | /Ac/L1/Energy/Forward | <- kWh |  
inverter/MC1/ch0/P_AC |   | /Ac/L1/Power | <- W |  
inverter/MC1/ch0/P_AC |   | /Ac/Power | <- W |  

Currently the /Position of each deviceInstance is not set and assumed as 0. (0<- 0=AC input 1; 1=AC output; 2=AC input 2) This correct value has to be taken from the installation.

Currently the registration is done manuaually, this allows for simple unregistration if wanted. This could become an automatic registration on appearing inverters.

Currently the connection status of the AhoyDTU or the inverters (they disappear during night) does not affect registration status.

Currently the firmware value of the inverter instances is not taken into account, because it cannot be assigned to the inverter instance, but only to the DBus device.

 