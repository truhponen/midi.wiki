This documentation is about ...

* <a href=https://europe.yamaha.com/en/products/music_production/music-production-studios/seqtrak/index.html target="_blank">Yamaha SEQTRAK</a>
* [M-VAVE (CUVAVE) Chocolate](http://www.cuvave.com/productinfo/724103.html)

<a href=https://europe.yamaha.com/en/products/music_production/music-production-studios/seqtrak/index.html target="_blank">Yamaha SEQTRAK</a>

### Background

My kid plays flute and accompanies himself with SEQTRAK. Due to nature of flute it is not possible to change patterns by hand.

### Goal

Change change pattern of tracks with click of a button.

### Plan

Send custom midi message from M-VAVE (CUVAVE) Chocolate to Yamaha Seqtrak.

### Steps

1. Download CubeSuite [from M-VAVE's (very suspicious) web page](http://www.cuvave.com/appdownload)
2. Download SEQTRAK's Data list [from Yamaha's web page](https://europe.yamaha.com/en/products/contents/music_production/downloads/manuals/index.html?l=en&c=music_production&k=seqtrak+data+list)
3. Define custom Midi code to change patterns (detailed instructions below)
4. Update M-VAVE (CUVAVE) Chocolote using CubeSuite (detailed instructions below)

### Instructions to define custom Midi code to change patterns

All necessary information to define customer Midi code to change patterns is in SEQTRAL's Data list. 

Basic values are from section "(3-5) SYSTEM EXCLUSIVE MESSAGES / (3-5-2) PARAMETER CHANGE / (3-5-2-1) NATIVE PARAMETER CHANGE, MODE CHANGE" on page 89. Address and data values are from different parts of documentation. Values are hex-numbers which are used in CubeSuite custom Midi setup. Decimal numbers in brackets.

* Exclusive status: F0 (240)
* YAMAHA ID: 43 (67)
* Device Number: 10 (16)
    * I just replaced "n" with "0" not sure if correct but works in this case
* Group ID High: 7F (127)
* Group ID Low: 1C (28)
* Model ID: 0C (12)
* Address High: 30 (48)
    * Page 93, Parameter block "Project Track"
* Address Mid: 50, 51 ... 5A (80-90)
    * Page 93, Parameter block "Project Track"
    * Replace "p" with track number (0, 1, 2, 3, 4, 5, 6, 7, 8, 9, A)
* Address Low: 0F (15)
    * Page 108, Parameter name "Pattern Select"
* Data: 00, 01... 05 (0-5)
    * Page 108, Parameter name "Pattern Select"
* End of Exclusive: F7 (247)

Channel sequence and names are listed on page 2 of SEQTRAL's Data list (just remember that "0" is the 1st number)

For example, Midi command to change 1st ("KICK") track's pattern to 1st pattern... 

```
F0 43 10 7F 1C 0C 30 50 0F 00 F7
```

Another example, Midi command to change 3rd (CLAP") track's (page 2) pattern to 2nd... 

```
F0 43 10 7F 1C 0C 30 52 0F 01 F7
```

Changing multiple patterns at the same time (CubeSuite or MIDI standard has some kind of limitation)

```
F0 43 10 7F 1C 0C 30 50 0F 00 F7
F0 43 10 7F 1C 0C 30 51 0F 00 F7
F0 43 10 7F 1C 0C 30 52 0F 00 F7
F0 43 10 7F 1C 0C 30 53 0F 00 F7
F0 43 10 7F 1C 0C 30 54 0F 00 F7 
```

### Instructions to update M-VAVE (CUVAVE) Chocolote using CubeSuite