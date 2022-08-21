# Example: Use of “Host Switch Channel”

## Use Case

Assume there are two machines, one (“alpha”) and two (“beta”), and both use common HID devices. You want to control both machines with the same HID devices, a mouse and a keyboard. Both must support `change host`, and the keyboard has keys for “Host Switch Channel's” to control attachment to host.

Both machines must run `solaar` for this to work.

## Configuration

The id for the mouse and keyboard can be found in the info-pane as the “serial” value, or by running the command

```bash
solaar show | grep -iE '(serial|codename)'
```
In my case this gives

```text
  Serial       : 1E6B9EDF
     Codename     : MX Anywhere 3
     Serial number: 68E82CD5
     Codename     : MX Keys
     Serial number: 98242B65
```

On the first machine a rules file is created as `~/.config/solaar/rules.yaml`

```yaml
%YAML 1.3
---
- Key: [Host Switch Channel 2, pressed]
- Set: [68E82CD5, change-host, 1]
- Set: [98242B65, change-host, 1]
- Execute: [notify-send, --category=device, --expire-time=3000, --app-name=solaar,
    --icon=/usr/share/solaar/icons/solaar.svg, Change host, Switched HID's to “beta”]
...
```

and on the second machine a file is created as

```yaml
%YAML 1.3
---
- Key: [Host Switch Channel 1, pressed]
- Set: [68E82CD5, change-host, 0]
- Set: [98242B65, change-host, 0]
- Execute: [notify-send, --category=device, --expire-time=3000, --app-name=solaar,
    --icon=/usr/share/solaar/icons/solaar.svg, Change host, Switched HID's to “alpha”]
...
```

Note that the hosts are zero-based in the rules file, while they are one-based in the GUI.

In the GUI go to “Key/Button Diversion” for the keyboard, and change “Host Switch Channel 1” for beta to “Diverted”. Make a similar change for “Host Switch Channel 1” for alpha.

It should not be necessary to edit the rules with the Rule editor, but the rules could instead be created in the GUI. If the rules are not created in the Rule editor, then you should now restart `solaar`.

## Issues

One of the devices can be offline, and then be left while the other does the change. Usually the mouse will wake up on the previous host when that happen, but occasionally I found the keyboard to be the one abandoned on the previous host. That is somewhat weird. Often the state is fixed by reattempting the change once more, or changing back end then retry the change once more.