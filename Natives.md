**Divides a string by breaking words**
* **SendClientMessageSeparate**`(playerid, color, const message[], mode = 0, MaxLen = 144)`
> playerid, color, const message[] - **They do the same functions as in SendClientMessage**
> 
> mode - **It has 2 modes, 0 is a normal line-breaking mode, 1 is a mode in which 3 dots are added to messages (text.../...text.../...text)**
> 
> MaxLen - **The maximum length of the message at which the lines are split. Can't be more than 144 and less than 16 characters**

***

**Divides the string only in places where there is a separator character (can break words according to the mode if the symbol for separation is not found)**
* **SendClientMessageSeparateEx**`(playerid, color, const message[], mode = 0, MaxLen = 144, separator = ' ')`
> playerid, color, const message[] - **They do the same functions as in SendClientMessage**
> 
> mode - **It has 2 modes, 0 is a normal line-breaking mode, 1 is a mode in which 3 dots are added to messages (text.../...text.../...text)**
> 
> MaxLen - **The maximum length of the message at which the lines are split. Can't be more than 144 and less than 16 characters**
> 
> separator - **Separator character**

***

**Divides the string only in places where there is a separator character (Can split words if the separator character is not found)**
* **SendClientMessageSeparateExEx**`(playerid, color, const message[], MaxLen = 144, separator = ' ', const GapStr[] = "...", bool:AlwaysAddGapStr = false)`
> playerid, color, const message[] - **They do the same functions as in SendClientMessage**
> 
> MaxLen - **The maximum length of the message at which the lines are split. Can't be more than 144 and less than (8+lenGap+1+lenGap+1) characters**
> 
> separator - **Separator character**
>
>GapStr - **The text that will be put when words are broken**
>
>AlwaysAddGapStr - **If true, set the break text always when splitting. If false, sets the break text only if the separator character is not found (as mod = 1)**