**You can use defines to quickly create intercepts of the standard SendClientMessage function**
* SEPARATE_METHOD_DISABLE - **Disables all interceptions of the SendClientMessage function, use if you need to implement your own interceptor**

* SEPARATE_METHOD_AS_IS - **A separator that breaks lines in the first available place so as not to break the HEX of the color, and automatically transfers the HEX to a new line if it was in the last line**

* SEPARATE_METHOD_GAP - **A separator that tears lines in the first available place, but adds marks at the end and beginning of the line in the form (text.../...text.../...text), also does not tear HEX colors and automatically transfers HEX to a new line if it was in the last line**

* SEPARATE_METHOD_CHAR_MOD_0 - **A separator that divides strings by character (a space according to the standard), if it does not find a separator character, the SEPARATE_METHOD_AS_IS method will be applied, it also does not tear HEX colors and does color transfer**

* SEPARATE_METHOD_CHAR_MOD_1 - **A separator that divides strings by character (space according to the standard), if it does not find a separator character, the SEPARATE_METHOD_GAP method will be applied, it also does not tear HEX colors and does color transfer, this define is set according to the standard, if any of the above were not used**
