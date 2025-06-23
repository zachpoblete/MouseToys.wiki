I'll first explain fix-x2-shortcuts.ahk because it's simpler.

## Why fix-x2-shortcuts.ahk is needed

These are the contents of fix-x2-shortcuts.ahk:

```AHK
*XButton2 Up:: return

#HotIf GetKeyState('XButton2', 'P')
    *MButton:: return
    *LButton:: return
    *RButton:: return
#HotIf
```

`*XButton2 Up:: return` is needed because without it, after X2 is released for every X2 shortcut, X2 would perform its native function.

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

To make creating hotkeys for X2+M, X2+L, and X2+R that fire on release easier less prone to error, I've made every X2 hotkey file include these fixes.

## Why fix-x1-shortcuts.ahk is needed

