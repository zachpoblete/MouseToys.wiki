I'll first explain fix-x2-shortcuts.ahk because it's simpler.

## Why fix-x2-shortcuts.ahk is needed

These are the contents of fix-x2-shortcuts.ahk:

```AHK
*XButton2 Up:: return

#HotIf GetKeyState('XButton2', 'P')
    MButton:: return
    LButton:: return
    RButton:: return
#HotIf
```

`*XButton2 Up:: return` is needed because normally, X2 performs its native function on release. Without `*XButton2 Up:: return`, after X2 is released for every X2 shortcut, X2 would perform its native function.

The #HotIf requires a lengthier explanation.

Let's say we want to make an X1+M+L and an X2+M hotkey, both firing on the release of their suffix keys. Let's code it:

```AHK
#HotIf GetKeyState('XButton1', 'P')
    MButton & LButton Up:: ToolTip("X1+M+L")
#HotIf GetKeyState('XButton2', 'P')
    MButton Up:: ToolTip("X2+M")
#HotIf
```

Something unexpected happens when you test X2+M. The native function of MButton goes through when it's pressed.

This is because, according to [the docs](https://www.autohotkey.com/docs/v2/lib/_HotIf.htm#general-remarks), "#HotIf also restores prefix keys to their native function when appropriate".

So what happened was that since the MButton & LButton Up hotkey makes MButton a prefix key and it's under a #HotIf, the native function of MButton is restored "when appropriate". Using our example, it seems the native function of MButton is restored when under any #HotIf condition that isn't `#HotIf GetKeyState('XButton1', 'P')`. So the native function of MButton is restored for `#HotIf GetKeyState('XButton2', 'P')`

To disable the native function of MButton, we add `MButton:: return`:

```AHK
#HotIf GetKeyState('XButton1', 'P')
    MButton & LButton Up:: ToolTip("X1+M+L")
#HotIf GetKeyState('XButton2', 'P')
    MButton:: return
    MButton Up:: ToolTip("X2+M")
#HotIf
```

Note that the MButton hotkey fires on release along with the MButton Up hotkey. [As the docs say](https://www.autohotkey.com/docs/v2/Hotkeys.htm#combo), "If there is both a key-down hotkey and a [key-up](https://www.autohotkey.com/docs/v2/Hotkeys.htm#keyup) hotkey, both hotkeys are fired at once."

To make creating hotkeys for X2+M, X2+L, and X2+R that fire on release easier less prone to error, I've made every X2 hotkey file include these fixes.

## Why fix-x1-shortcuts.ahk is needed

### Edit: This section isn't relevant anymore because I no longer have the `XButton1 & WheelDown` and `XButton1 & WheelUp` hotkeys. See [commit that changes this]. But I'll leave it here for now since it's still part of the code (for now).

These are the contents of fix-x1-shortcuts.ahk:

```AHK
*XButton1 Up:: return

#HotIf GetKeyState('XButton1', 'P')
    MButton:: return
    LButton:: return
    RButton:: return
    *MButton:: return
    *LButton:: return
    *RButton:: return
#HotIf
```

For context, I have these hotkeys in my code:

```AHK
XButton1 & WheelDown:: AltTab
; or
XButton1 & WheelUp::   ShiftAltTab
```

You might notice that these hotkeys don't follow [my method of making hotkeys](https://github.com/zachpoblete/MouseToys/wiki/Why-the-hotkeys-are-made-the-way-are-(it's-because-of-the-3%E2%80%90button-combinations)). They should be under a #HotIf, but the AltTab and ShiftAltTab commands are [not affected by #HotIf](https://www.autohotkey.com/docs/v2/Hotkeys.htm#AltTabRemarks). So we have to make X1 a prefix key.

The first effect of making X1 a prefix key is that X1 loses its native function, so `*XButton1 Up:: return` isn't actually needed. But I still include it in fix‐x1‐shortcuts.ahk so that X1 doesn't perform its native function even without the X1+W hotkeys.

The second effect is that pressing X1 shortcuts while holding down any standard modifiers gets the suffix keys stuck. See [this forum post I made](https://www.autohotkey.com/boards/viewtopic.php?f=82&t=125851) for a more detailed description of the issue. It may be a bug, but then again, [the docs say](https://www.autohotkey.com/docs/v2/Hotkeys.htm#combo), "Combinations which your keyboard hardware supports can usually be detected by using #HotIf and GetKeyState, but **the results may be inconsistent**" (Emphasis is my own.)

Anyway, the way to solve the second effect is with these hotkeys:

```AHK
#HotIf GetKeyState('XButton1', 'P')
    *MButton:: return
    *LButton:: return
    *RButton:: return
#HotIf
```

Lastly, I still include

```AHK
#HotIf GetKeyState('XButton1', 'P')
    MButton:: return
    LButton:: return
    RButton:: return
#HotIf
```

because if I ever removed the X1+W hotkeys, the native functions of the suffix keys could go through (for the same reasons as X2).

To clarify, the issues brought by the X1+W hotkeys has nothing to do with the AltTab and ShiftAltTab commands. These commands simply force us to use prefix keys and not #HotIf.