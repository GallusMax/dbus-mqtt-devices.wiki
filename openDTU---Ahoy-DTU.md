This is about integrating the Hoymiles Module Inverter as pvinverter Instances. There are ESPxx Controller Projects publishing current values on mqtt. No question each of them feeds its own bunch of topics. I found the Ahoy solution convincing.

Here I will describe how to mangle these publications in order to feed into victron pvinverter topics. Spoiler: NodeRed is your friend.
