These were originally the AltTab hotkeys:

```AHK
XButton1 & WheelDown:: AltTab
XButton1 & WheelUp::   ShiftAltTab
```

They worked fine, but I also had these hotkeys to change the volume:

```AHK
#HotIf GetKeyState('XButton1', 'P')
    RButton & WheelUp::   Send("{Volume_Up}")
    RButton & WheelDown:: Send("{Volume_Down}")
#HotIf
```

The first issue appears when you put them into one script like this:

```AHK
#HotIf GetKeyState('XButton1', 'P')
    RButton & WheelUp::   Send("{Volume_Up}")
    RButton & WheelDown:: Send("{Volume_Down}")
#HotIf

XButton1 & WheelDown:: AltTab
XButton1 & WheelUp::   ShiftAltTab
```

If you try activate the X1+R+W hotkeys, the X1+W hotkeys are activated instead. This is solved by moving the X1+W hotkeys above the X1+R+W hotkeys:

```AHK
XButton1 & WheelDown:: AltTab
XButton1 & WheelUp::   ShiftAltTab

#HotIf GetKeyState('XButton1', 'P')
    RButton & WheelUp::   Send("{Volume_Up}")
    RButton & WheelDown:: Send("{Volume_Down}")
#HotIf
```

The reason this happens because, [as Lexikos notes](https://www.autohotkey.com/boards/viewtopic.php?f=14&t=125819), "there are no documented guarantees about the precedence of custom combinations when more than one combination could apply". Similarly, [the docs say](https://www.autohotkey.com/docs/v2/Hotkeys.htm#combo), "Combinations of three or more keys are not supported. Combinations which your keyboard hardware supports can usually be detected by using #HotIf and GetKeyState, but the results may be inconsistent."

But there is still the second issue: If you change the volume, you can't AltTab without having to release X1.

To understand why, let's look at a simpler case using keyboard keys:

```AHK
1 & 3:: ToolTip("1 & 3")
#HotIf GetKeyState('1', 'P')
    2 & 3:: ToolTip("1 & 2 & 3")
#HotIf
```

The same issue shows up: Activate the <kbd>1</kbd>+<kbd>2</kbd>+<kbd>3</kbd> hotkey, and you can't activate the <kbd>1</kbd>+<kbd>3</kbd> hotkey without having to release <kbd>1</kbd>.

This can still be simplified:

```AHK
1 & 3:: ToolTip("1 & 3")
2 & 3:: ToolTip("2 & 3")
```

Again, if you press <kbd>1</kbd>+<kbd>2</kbd>+<kbd>3</kbd>, which activates that <kbd>2</kbd>+<kbd>3</kbd> hotkey, you can't activate the <kbd>1</kbd>+<kbd>3</kbd> hotkey without having to release <kbd>1</kbd>.

I would report this as a bug, but the use case here doesn't make. It only makes sense when the <kbd>2</kbd>+<kbd>3</kbd> hotkey is converted to the 3-button hotkey <kbd>1</kbd>+<kbd>2</kbd>+<kbd>3</kbd>.

But because 3-button combinations aren't supported by AHK, this wouldn't be considered a bug to fix. So we'll have to solve it ourselves.

One solution is to convert the `1 & 3` hotkey to a `3` hotkey under the #HotIf:

```AHK
#HotIf GetKeyState('1', 'P')
    3::     ToolTip("1 & 3")
    2 & 3:: ToolTip("1 & 2 & 3")
#HotIf
```

But this doesn't work right now for our mouse hotkeys because [the AltTab commands aren't affected by #HotIf](https://www.autohotkey.com/docs/v2/Hotkeys.htm#AltTabRemarks).

To fix this, we can make our own AltTab functions.

I have two solutions. I'll discuss why I have two after presenting the solutions.

Solution #1:

```AHK
#HotIf GetKeyState('XButton1', 'P')
    WheelDown:: {
        Send('{Alt Down}{Tab}')
        KeyWait("XButton1")
        Send('{Alt Up}')
    }
    WheelUp:: {
        Send('{Alt Down}+{Tab}')
        KeyWait("XButton1")
        Send('{Alt Up}')
    }
    !WheelDown:: Send("{Tab}")
    !WheelUp::   Send("+{Tab}")
#HotIf
```

Solution #2:

```AHK
#MaxThreadsPerHotkey 2
; Set the max threads per hotkey to 2 because these hotkeys use KeyWait to wait
; for the release of XButton1 to work continuously, but KeyWait prevents the
; hotkeys from firing again if the max threads per hotkey is the default 1.
    #HotIf GetKeyState('XButton1', 'P')
        *WheelDown:: CycleWindowsRecentlyUsed("XButton1")
        *WheelUp::   CycleWindowsReverseUsed("XButton1")
    #HotIf
#MaxThreadsPerHotkey 1

CycleWindowsRecentlyUsed(prefixKey) {
    CycleWindowsOrderUsed(prefixKey, "{Tab}")
}

CycleWindowsReverseUsed(prefixKey) {
    CycleWindowsOrderUsed(prefixKey, "+{Tab}")
}

CycleWindowsOrderUsed(prefixKey, tab) {
    static _isCycling := false

    if _isCycling {
        Send(tab)
        return
    }

    _isCycling := true
    Send('{Alt Down}' . tab)

    KeyWait(prefixKey)
    Send('{Alt Up}')
    _isCycling := false
}
```

The first solution is shorter but doesn't work if you want to make the AltTab hotkey a 3-button combination due to needing to use `&` in the hotkey to make a custom combination. ["Unlike a normal hotkey, custom combinations act as though they have the wildcard (*) modifier by default."](https://www.autohotkey.com/docs/v2/Hotkeys.htm#combo)

The second solution uses `*Wheel` instead of `Wheel`. The benefit of this is that the hotkey can easily be made into a 3-button combination. It also doesn't require the extra `!Wheel` hotkeys; I don't know how to name the functions used by the four hotkeys in Solution #1, but you can see that I was able to name the functions in Solution #2. The downside of solution #2 is that it affects the Accelerated Scroll hotkeys as you'll see. This makes it an even longer solution than I've shown.

These are the Accelerated Scroll hotkeys:

```AHK
WheelUp::
WheelDown::
{
    AcceleratedScroll()
}
```

If we were to use Solution #2, when pressing X1+Wheel, Accelerated Scroll would actually activate. This is because `*Wheel` and `Wheel` are not [variants](https://www.autohotkey.com/docs/v2/lib/_HotIf.htm#variant) of each other but different hotkeys. If either `*Wheel` or `Wheel` were the only hotkeys in a script, then they could be activated using X1+Wheel. But when both `*Wheel` and `Wheel` are present and X1+Wheel is pressed, it seems AHK gives precedence to `Wheel`.

To fix this, you need to put the Accelerated Scroll hotkeys under a #HotIf:

```AHK
#HotIf not GetKeyState("XButton1", "P")
WheelUp::
WheelDown::
{
    AcceleratedScroll()
}
#HotIf
```

And then, another issue appears if you have the code above with an X2 shortcut:

```AHK
#HotIf not GetKeyState("XButton1", "P")
WheelUp::
WheelDown::
{
    AcceleratedScroll()
}

#HotIf GetKeyState("XButton2", "P")
WheelUp::
WheelDown::
{
    ToolTip(thisHotkey)
}

```

Both #HotIf conditions can be true at the same time. To fix this, we edit the #HotIf of the Accelerated Scroll hotkeys:

```AHK
#HotIf not (GetKeyState("XButton1", "P") or GetKeyState("XButton2", "P"))
WheelUp::
WheelDown::
{
    AcceleratedScroll()
}
#HotIf
```

What's worse is that because I toggle the Accelerated Scroll hotkeys using Hotkey(), there needs to be a corresponding HotIf() before using Hotkey() on the Accelerated Scroll hotkeys.

I prefer hotkeys not affecting hotkeys, so I currently use Solution #1. I've documented Solution #2 so that I know why I don't use it.