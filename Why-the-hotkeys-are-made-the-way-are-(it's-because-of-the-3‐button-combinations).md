You can make 3-button combinations in AHK, but unexpected problems appear when you do so.

It's best to read [this section of the AHK docs](https://www.autohotkey.com/docs/v2/Hotkeys.htm#combo) in full first for good context. According to the docs, "Combinations of three or more keys are not supported. Combinations which your keyboard hardware supports can usually be detected by using #HotIf and GetKeyState, but the results may be inconsistent."

Legend:
- X2 is XButton2
- L is LButton
- R is RButton

Let's say we want to set some custom combinations: X2+L, X2+R, and X2+L+R. (X2+L+R is a 3-button combination.)

Note that L is a custom prefix key because of X2+L+R. Due to this, AHK makes X2+L fire when you release L. Let's just make every hotkey fire when you release its suffix key for consistency.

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

---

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

As I mentioned, after activating X2+L+R, X2+L gets activated when L is released. We can fix this:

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

And this is why the hotkeys are made the way they are.

As for why some hotkeys use Debounce(). See ____