# Advanced Features
While the program is deceptively simple, chaining it together with other programs by people in the community can create some fun results!

## Discord Plays... an actual 3DS?
Despite not having circle pad support quite supported in my program yet, you can actually connect this program to a New3DS(XL) over wifi and have the bot control the 3DS.
1. You MUST be using a NEW 3DS. Original 3DS don't have the hardware needed for streaming wirelessly.
2. Your 3DS MUST be homebrewed. If yours isn't you can do so here: https://3ds.hacks.guide/
3. Once all steps are completed, get your homebrew'd 3DS ready for streaming by following this guide: https://gbatemp.net/threads/3ds-screen-recording-without-a-capture-card-ntr-cfw-method.423445/
4. Once all that's set up and you can see the 3DS on the screen using kit-kat-slim, we can start implementing input redirection.
5. Grab this program (https://github.com/mastermune/InputRedirectionClient-Qt/releases) and extract the zip somewhere.
6. Place the kit-kat-slim exe that you downloaded in the second guide in the extracted folder from step 5.
7. Grab this program (https://github.com/mikew/xarcade-xinput/releases/tag/latest) and extract the zip somewhere.
8. Run `install driver.exe` in the xarcade-xinput folder, then run `XArcade XInput.exe`
9. A new tab should open in your browser.
10. Click on the three dots next to one of the presets.
11. Put the following code in, and click **SAVE AS NEW**:
```
{
    "A": [0, "B"],
    "B": [0, "A"],
    "X": [0, "X"],
    "Y": [0, "Y"],

    "Up": [0, "Up"],
    "Down": [0, "Down"],
    "Left": [0, "Left"],
    "Right": [0, "Right"],
    
    "R": [0, "LeftStickY"],
    "F": [0, "LeftStickY", -1],
    "D": [0, "LeftStickX", -1],
    "G": [0, "LeftStickX"]
    
}
```
12. Start kit-kat-slim and connect to the 3DS. Push "Input Redirection". If kit-kat-slim is in the same folder as the input redirection it should open.
13. Follow the instructions in the input redirection program on the 3DS.
14. If you did everything right, once Input Redirection is enabled in Luma, you should be able to control the actual 3DS using the keybinds we assigned earlier!

## Troubleshooting
"The stream/input redirection stops working if I open a Pokemon game!"

Yep, this is a Nintendo problem, basically, in order to use NFC, the games turn off the Wifi of the console. So let's turn that off.

While you're on the main title screen of XY/ORAS/SM/USUM push the big red button on kit-kat-slim and then reboot the game. When you push play, you should get an error that says "Communication Failed." Pushing OK, should take you into the game, and everything should work properly!