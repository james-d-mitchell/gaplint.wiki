This page includes some details of how enable inline `gaplint` warnings within VSCode. This guide has been tested using a standard Ubuntu setup, however it should be very similar for users using `gaplint` and `VSCode` through the [Windows Subsystem for Linux (WSL)](https://learn.microsoft.com/en-us/windows/wsl/) or other similar setups.

This guide assumes you have a working version of [`pip`](https://pip.pypa.io/en/stable/) and VSCode.

## 1. Install `gaplint`

The first step is to install `gaplint`:
``` console
$ pip install gaplint
```

To check you have installed gaplint correctly, you can ask to see the version you have installed:
```console
$ gaplint --version
gaplint version x.x.x
```

## 2. Installing the `gaplint` extension in VSCode

To allow `gaplint` to interact with VSCode, it is necessary to install the [gaplint linter VSCode extension](https://marketplace.visualstudio.com/items?itemName=reiniscirpons.gaplint). This can be done by opening the control panel (usually done by pressing <kbd>Ctrl</kbd>+<kbd>P</kbd>) and pasting the following:
```
ext install reiniscirpons.gaplint
```

This should install the `gaplint` extension, in addition to [the gap extension](https://marketplace.visualstudio.com/items?itemName=gap.gap) for syntax highlighting, and the [GAP.tst extension](https://marketplace.visualstudio.com/items?itemName=reiniscirpons.gaptst) for syntax highlighting in test files.

## 3. Telling the extension where to find `gaplint`

After step 2., it is possible that your extension will work with no further intervention required. However, it is sometimes necessary to tell the extension where `gaplint` has been installed, if it is in a non-standard location. To find out where you have `gaplint` installed, use `which gaplint`:

```console
$ which gaplint # This will almost certainly give a different output for you!
/home/me/miniforge3/envs/my-gap-environment/bin/gaplint
```

Next, open your VSCode settings (usually by pressing <kbd>Ctrl</kbd>+<kbd>,</kbd>) and search for the `Gaplint:Path` setting. Take the path you found above, and add that as a path in the `Gaplint:Path` setting:

<img width="1402" height="306" alt="image" src="https://github.com/user-attachments/assets/297b0bfb-dc89-48fd-988e-2a734fde14fc" />

## Testing your setup
Create a file called `test.g` containing the following lines:
```gap
thing := function(x)
    local i,j;
    Print( "Hello world" ) ;
end;
```

Running `gaplint` on this file from the command line gives:
```console
$ gaplint test.g
Analysing 1 files with 49 / 49 rules!
tmp.g:1: Unused local variables: i, j [W000/analyse-lvars]
tmp.g:1: Unused function arguments: x [W046/unused-func-args]
tmp.g:2: Exactly one space required after comma [W010/space-after-comma]
tmp.g:3: No space allowed after bracket [W012/space-after-bracket]
tmp.g:3: No space allowed before bracket [W013/space-before-bracket]
Analysed 1 files in 0.02s, found 5 errors!
```

If the `gaplint` extension has been setup correctly, you should be able to see all of the above issues in the "Problems" panel (usually by pressing <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>M</kbd>), with corresponding warning squiggles in your editor:

<img width="1497" height="434" alt="image" src="https://github.com/user-attachments/assets/da122d82-118d-42b3-b1f1-78c336e1bcd1" />

(For some reason, each problem appears twice in my Problems panel. I'm not sure why it does that ...)

