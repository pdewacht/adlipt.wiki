# ADPATCH Tested Games

The games in this table have been tested to work with ADPATCH.

Any game that uses the same sound engine as one of these will probably
as well. Below the table are notes on specific sound engines.

| Name                                     | Developer / Publisher  | More info                                |
| -----------------------------------------|----------------------- | ---------------------------------------- |
| Bio Menace                               | Apogee Software        | [Early id Software](#early-id-software)  |
| Colonel's Bequest                        | Sierra                 | [Sierra SCI engine](#sierra-sci-engine)  |
| Commander Keen: Aliens Ate My Babysitter | id Software            | [Early id Software](#early-id-software)  |
| Commander Keen: Goodbye, Galaxy          | id Software            | [Early id Software](#early-id-software)  |
| Commander Keen: Keen Dreams              | id Software            | [Softdisk games](#softdisk-games)        |
| Dangerous Dave Goes Nutz!                | Softdisk               | [Softdisk games](#softdisk-games)        |
| Dangerous Dave's Risky Rescue            | Softdisk               | [Softdisk games](#softdisk-games)        |
| Don't Go Alone                           | Accolade               | [Adlib SOUND.COM](#adlib-sound-com)      |
| Doom                                     | id Software            | [DMX engine](#dmx-engine)                |
| Doom II                                  | id Software            | [DMX engine](#dmx-engine)                |
| Freddy Pharkas: Frontier Pharmacist      | Sierra                 | [Sierra SCI engine](#sierra-sci-engine)  |
| Gabriel Knight: Sins of the Fathers      | Sierra                 | [Sierra SCI engine](#sierra-sci-engine)  |
| Heretic                                  | Raven Software         | [DMX engine](#dmx-engine)                |
| Hero's Quest I: So You Want to Be a Hero | Sierra                 | [Sierra SCI engine](#sierra-sci-engine)  |
| Jones in the Fast Lane                   | Sierra                 | [Sierra SCI engine](#sierra-sci-engine)  |
| King's Quest IV                          | Sierra                 | [Sierra SCI engine](#sierra-sci-engine)  |
| King's Quest V                           | Sierra                 | [Sierra SCI engine](#sierra-sci-engine)  |
| King's Quest VI                          | Sierra                 | [Sierra SCI engine](#sierra-sci-engine)  |
| Laura Bow in: The Dagger of Amon Ra      | Sierra                 | [Sierra SCI engine](#sierra-sci-engine)  |
| Leisure Suit Larry I (VGA remake)        | Sierra                 | [Sierra SCI engine](#sierra-sci-engine)  |
| Leisure Suit Larry II                    | Sierra                 | [Sierra SCI engine](#sierra-sci-engine)  |
| Leisure Suit Larry III                   | Sierra                 | [Sierra SCI engine](#sierra-sci-engine)  |
| Major Stryker                            | Apogee Software        | [Early id Software](#early-id-software)  |
| Police Quest II                          | Sierra                 | [Sierra SCI engine](#sierra-sci-engine)  |
| Police Quest III                         | Sierra                 | [Sierra SCI engine](#sierra-sci-engine)  |
| Quest for Glory I (VGA remake)           | Sierra                 | [Sierra SCI engine](#sierra-sci-engine)  |
| Quest for Glory II                       | Sierra                 | [Sierra SCI engine](#sierra-sci-engine)  |
| Quest for Glory III                      | Sierra                 | [Sierra SCI engine](#sierra-sci-engine)  |
| Quest for Glory IV                       | Sierra                 | [Sierra SCI engine](#sierra-sci-engine)  |
| Raptor: Call of the Shadows              | Apogee Software        | [DMX engine](#dmx-engine)                |
| Rick Dangerous 2                         | Core Design            | [Adlib SOUND.COM](#adlib-sound-com)      |
| Space Quest I (VGA remake)               | Sierra                 | [Sierra SCI engine](#sierra-sci-engine)  |
| Space Quest IV                           | Sierra                 | [Sierra SCI engine](#sierra-sci-engine)  |
| Space Quest V                            | Sierra                 | [Sierra SCI engine](#sierra-sci-engine)  |
| Spellcasting 101                         | Legend Entertainment   | [Adlib SOUND.COM](#adlib-sound-com)      |
| Strife                                   | Rogue Entertainment    | [DMX engine](#dmx-engine)                |
| The Kingdom of Syree                     | Everlasting Software   | [Adlib SOUND.COM](#adlib-sound-com)      |
| Wolfenstein 3D                           | id Software            | [Early id Software](#early-id-software)  |


# Sound engines

## Adlib SOUND.COM

Some early games and music software used Adlib's `SOUND.COM` driver.
The game might ship a version of this driver or it might assume you
received a copy of the driver with your sound card.

ADPATCH can patch version 1.51 of this driver (the latest version). You
can find it on the Adlib disk in [the VOGONS Vintage Driver
Library](http://www.vogonsdrivers.com/index.php?catid=52).
If a game shipped with an older version, you can just replace it.


## Sierra SCI Engine

Patch the `ADL.DRV` file and configure the game for Adlib music using
the INSTALL program. Expected output:

    Applying patch: Sierra SCI Adlib output (variant xxx)

There are many variants of this driver, I think I've got patches for
all of them except for a variant used in a couple of 1990 releases.

Known not to work:

- King's Quest I (EGA remake): "Patch failed"
- Sorcerian: "Patch failed"
- The Incredible Machine 2. My copy comes with the SCI drivers, but it
  looks like the game doesn't actually use them. Odd.


## DMX Engine

DMX was a sound engine that was most notably used in Doom. This patch
only works for later versions of the engine; Doom v1.9 works, earlier
versions might not.

Patch the main EXE file and configure the game for Adlib music in the
SETUP program. Expected output:

    Applying patch: DMX engine Adlib output (part A)
    Applying patch: DMX engine Adlib output (part B)
    Applying patch: DMX engine Adlib detection


## Early id Software

"Early id Software" means anything based on the Commander Keen and
Wolfenstein 3D engines. Some Apogee titles also used this code.

Patch the main EXE file (though the EXE will usually be compressed,
see the note about UNP). Expected output:

    Applying patch: Early id Software Adlib output
    Applying patch: Early id Software Adlib check


## Softdisk Games

This patch covers a couple of games published by Softdisk.

Patch the main/largest EXE file. Expected output:

    Applying patch: Softdisk/Dangerous Dave Adlib output
    Applying patch: Early id Software Adlib check

Note: Keen Dreams has a big "Music" option in its menu. This option
doesn't do anything, the music was removed at the last minute before
release to make the game fit on a 360K floppy.
