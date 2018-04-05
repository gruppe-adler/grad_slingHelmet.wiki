## Whitelist? What Whitelist?
GruppeAdlerSlingHelmet implements a "Whitelist" for supported headgear, to make sure the attachment of the slung helmet doesn't look odd.

## Adding to the whitelist including in the mod
Of course you can add your classnames directly to our included list of supported helmets. This will ensure that everyone who has GruppeAdlerSlingHelmet loaded can sling those helmets, without any further scripting in the mission. This is really handy for mod creators who want to ensure compatibility, or if you find a helmet, that you think we overlooked and should be able to be slung.  

A list of all currently supported helmets can be found [here](https://github.com/DerZade/GruppeAdlerSlingHelmet/blob/master/addons/GRAD_slingHelmet/allowedHeadgear.hpp).  
  
If you want to save us work and time you can just open a pull request where you added the classnames to the [allowedHeadgear.hpp](https://github.com/DerZade/GruppeAdlerSlingHelmet/blob/master/addons/GRAD_slingHelmet/allowedHeadgear.hpp). If that is to much work for you or you don't know how to open a Pull request and you're to lazy to use google, please send us the classnames in the following format. (including quotation marks and commas)
```cpp
"classname1",
"classname2",
"classname3",
```