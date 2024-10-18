## Quickstart

After installation you can change the class colors in the addon option.

(ESC -> Options -> Addon Tab -> "ColorTools Class Colors")

There is no Slash Command, Minimap Button or Addon Compartment entry.


## How to make your addon support CUSTOM_CLASS_COLORS
Basically, any time you’d look up a value in the `RAID_CLASS_COLORS` table, check for the existence of a global `CUSTOM_CLASS_COLORS` table and — if it exists — get the value from it instead:

Old:

    local color = RAIDCLASSCOLORS["SHAMAN"]

New:

    local color = (CUSTOMCLASSCOLORS or RAIDCLASSCOLORS)["SHAMAN"]



### Callback usage

If your addon creates a local upvalue (variable) for `RAID_CLASS_COLORS`, or maintains its own table of class colors, you should register for the `PLAYER_LOGIN` event and, when it fires, redirect your upvalue to `CUSTOM_CLASS_COLORS` or update your table with the values from `CUSTOM_CLASS_COLORS`.

It is strongly recommended that you also register for a callback to be notified when class colors are changed by the user, and update your upvalue or table when the callback is fired:


RegisterCallback

    CUSTOMCLASSCOLORS:RegisterCallback(method[, handler])

Registers a function to be called when values in `CUSTOM_CLASS_COLORS` are changed.

Arguments

• `method` — function or string
• `handler` — nil or table 
Details

• If `method` is a function, that function will be called when class colors are changed, with no arguments.
• If `method` is a string, `handler` is a table, and `handler[method]` is a function, that function will be called when class colors are changed, with `handler` as its first and only argument.
• If the provided arguments do not identify a valid function, an error will be thrown.
• If the function is already registered, nothing will happen.


UnregisterCallback

    CUSTOMCLASSCOLORS:UnegisterCallback(method[, handler])

Removes a function from the callback registry, so it will no longer be called when class colors are changed.

Arguments

• `method` — function or string
• `handler` — nil or table 
Details

• If the provided arguments do not identify a valid function, nothing will happen.
• If the function is not registered, nothing will happen.


Other API Functions

NotifyChanges

    CUSTOMCLASSCOLORS:NotifyChanges()

Notifies other addons that class colors have changed.


