## Introduction

You can make 3-button combinations in AHK, but unexpected problems appear when you do so.

It's best to read [this section of the AHK docs](https://www.autohotkey.com/docs/v2/Hotkeys.htm#combo) in full first for good context. According to the docs, "Combinations of three or more keys are not supported. Combinations which your keyboard hardware supports can usually be detected by using #HotIf and GetKeyState, but the results may be inconsistent."

Legend:
- X2 is XButton2
- L is LButton
- R is RButton

Let's say we want to set some custom combinations: X2+L, X2+R, and X2+L+R. (X2+L+R is a 3-button combination.)

Note that LButton is a custom prefix key because of X2+L+R. Due to this, AHK makes X2+L fire when you release L. Let's just make every hotkey fire when you release its suffix key for consistency.

## Trying different methods of creating the hotkeys

Okay, let's code it:

```AHK
XButton2 & LButton Up:: ToolTip("X2+L")
XButton2 & RButton Up:: ToolTip("X2+R")

#HotIf GetKeyState("XButton2", "P")
LButton & RButton Up:: ToolTip("X2+L+R")

#HotIf
```

Something unexpected happens when you test the code. When you try to activate X2+L+R, X2+R fires instead.

Watch what happens when we just move X2+R below X2+L+R:

```AHK
XButton2 & LButton Up:: ToolTip("X2+L")

#HotIf GetKeyState("XButton2", "P")
LButton & RButton Up:: ToolTip("X2+L+R")

#HotIf
XButton2 & RButton Up:: ToolTip("X2+R")
```

Now, we can activate X2+L+R.

But a new unexpected issue appears: After activating X2+L+R, when you release L, X2+L activates. But we'll talk about this later.

You might think that we can now activate X2+L+R because the `#HotIf` with no critera (the global variant) [always has the lowest precedence](https://www.autohotkey.com/docs/v2/lib/_HotIf.htm#variant); thus, AHK gets to check `#HotIf GetKeyState("XButton2", "P")` (where X2+L+R is under) before `#HotIf` (where X2+R is under).

But in our first code, X2+R was technically already under a #HotIf condition with no criteria; it was just invisible.

Remember what the docs say: "Combinations which your keyboard hardware supports can usually be detected by using #HotIf and GetKeyState, but the results may be inconsistent." [Lexikos himself said](https://www.autohotkey.com/boards/viewtopic.php?p=559371#p559371), "[T]here are no documented guarantees about the precedence of custom combinations when more than one combination could apply."

## Putting everything under #HotIf

Let's try something different. Let's try putting everything under `#HotIf GetKeyState("XButton2", "P")`:

```AHK
#HotIf GetKeyState("XButton2", "P")
LButton Up:: ToolTip("X2+L")
RButton Up:: ToolTip("X2+R")
LButton & RButton Up:: ToolTip("X2+L+R")

#HotIf
```

This is the method I use. Here's why:
* X2+L+R works
* Even with reordering the hotkeys, the behavior of each hotkey remains consistent
* More consistent looking than previous methods: XButton2 is not both a prefix key and a #HotIf condition; it's just a #HotIf condition.

This method comes with the caveat that you can activate X2+R in a weird way:
1. Press and hold R
2. Press and hold X2
3. Release R

(This is also the case X2+L.) But I'm fine with this since I don't have hotkeys like R+X2 anyway.

As I mentioned, after activating X2+L+R, X2+L gets activated when LButton is released. This is fixable.

We know that when X2+L is intentionally activated, LButton has just been pressed and released, so the prior key (A_PriorKey) should be LButton. If you think A_PriorKey should be X2, [the docs say](https://www.autohotkey.com/docs/v2/Variables.htm#PriorKey) that A_PriorKey is "[t]he name of the last key which was pressed prior to the most recent key-press or **key-release**" So, since LButton has just been released, A_PriorKey has been updated to the press of LButton.

We also know that when X2+L+R is intentionally activated, RButton has just been pressed and released, so A_PriorKey should be RButton.

In the X2+L hotkey, we can check if the prior key was LButton. If it is, X2+L was meant to be activated. If it isn't, X2+L wasn't meant to be activated.

```AHK
#HotIf GetKeyState("XButton2", "P")
LButton Up:: {
    if A_PriorKey != "LButton" {
        return
    }

    ToolTip("X2+L")
}

RButton Up:: ToolTip("X2+R")
LButton & RButton Up:: ToolTip("X2+L+R")

#HotIf
```

This is generalizable to XButton1 and other buttons, and this is why the hotkeys are made the way they are.

## Why the A_PriorKey check is not its own function

I used to include this part in a now-deleted function called IsThisMouseHotkeyCorrect().

```AHK
    if A_PriorKey != "LButton" {
        return
    }
```

I created this function so that the mouse hotkeys could be one-liners. But the problem is that not all mouse hotkeys could be one-liners and I was trying to generalize the code above so that it wouldn't run for hotkeys that didn't need it (like X2+R in our example). I've realized there are so many unique things to fix about mouse hotkeys that it's frequently better to just not abstract out functions because not abstracting in many cases is easier to maintain and read.

## Why some hotkeys use Debounce()

Hotkeys that have RButton as their suffix key use Debounce() because my RButton sometimes registers multiple clicks when I only clicked once. I've set DebounceIsOn to off in the public repo, but I have it on in my local repo.

Debounce() works by checking the time since the prior key. This is done using Lexikos's ScriptInfo() function.

Another way I've tried checking for the time since the prior key is with this:

```AHK
#InputLevel 1
RButton:: {
    if A_PriorHotkey = "RButton" and A_TimeSincePriorHotkey < 100 {
        ToolTip(A_TimeSincePriorHotkey)
        return
    }

    SendLevel(1)
    SendEvent("{Click R}")
}
#InputLevel 0
```

The idea is that my other shortcuts would detect the RButton click sent by the SendEvent. But the problem I ran into was that both my other shortcuts and this RButton hotkey would fire at the same time.