**Register the plugin in server.cfg in the plugins field MSGSeparator.dll (MSGSeparator.so for linux)**

* At the beginning of the mod after `#include <a_samp>` (according to the standard, the SEPARATE_METHOD_CHAR_MOD_1 mode will be used)

`#include <msg_separator>`
* Using other modes

`#include <a_samp>`

`#define SEPARATE_METHOD_GAP //The SEPARATE_METHOD_GAP mode will be used`

`#include <msg_separator>`