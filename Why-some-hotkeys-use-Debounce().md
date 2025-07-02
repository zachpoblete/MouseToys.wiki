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