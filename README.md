# USB-Rubber

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24613929.svg)](https://doi.org/10.5281/zenodo.24613929)
[![PlatformIO Registry](https://badges.registry.platformio.org/packages/salim-mrw/library/usbrubber.svg)](https://registry.platformio.org/libraries/salim-mrw/usbrubber)
[![Arduino Library](https://www.ardu-badge.com/badge/usbrubber.svg?)](https://www.ardu-badge.com/usbrubber)
[![Arduino Library List](https://img.shields.io/badge/Arduino%20Library-usbrubber-00979D?logo=arduino&logoColor=white)](https://www.arduinolibraries.info/libraries/usbrubber)
[![CodeFactor](https://www.codefactor.io/repository/github/salim-mrw/usb-rubber/badge)](https://www.codefactor.io/repository/github/salim-mrw/usb-rubber)
[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=salim-mrw_USB-Rubber&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=salim-mrw_USB-Rubber)
[![Ask DeepWiki](https://img.shields.io/badge/Ask-DeepWiki-blue?logo=gitbook&logoColor=white)](https://deepwiki.com/salim-mrw/USB-Rubber)
[![Architecture diagram](https://gitdiagram.com/diagram-badge.svg)](https://gitdiagram.com/salim-mrw/usb-rubber?utm_source=readme&utm_medium=badge)



[![GitHub release](https://img.shields.io/github/v/release/salim-mrw/USB-Rubber?include_prereleases&style=flat)](https://github.com/salim-mrw/USB-Rubber/releases)
[![GitHub license](https://img.shields.io/github/license/salim-mrw/USB-Rubber?style=flat)](https://github.com/salim-mrw/USB-Rubber/blob/main/LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/salim-mrw/USB-Rubber?style=flat)](https://github.com/salim-mrw/USB-Rubber/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/salim-mrw/USB-Rubber?style=flat)](https://github.com/salim-mrw/USB-Rubber/network/members)
[![GitHub issues](https://img.shields.io/github/issues/salim-mrw/USB-Rubber?style=flat)](https://github.com/salim-mrw/USB-Rubber/issues)
[![GitHub last commit](https://img.shields.io/github/last-commit/salim-mrw/USB-Rubber?style=flat)](https://github.com/salim-mrw/USB-Rubber/commits/main)
[![Supported Boards](https://img.shields.io/badge/Boards-Leonardo%20%7C%20Micro%20%7C%20ATmega32u4-blue)](https://github.com/salim-mrw/USB-Rubber)
[![USB HID](https://img.shields.io/badge/USB-Native%20HID-success)](https://github.com/salim-mrw/USB-Rubber)
[![Top Language](https://img.shields.io/github/languages/top/salim-mrw/USB-Rubber)](https://github.com/salim-mrw/USB-Rubber)
[![Code Size](https://img.shields.io/github/languages/code-size/salim-mrw/USB-Rubber)](https://github.com/salim-mrw/USB-Rubber)
[![Repo Size](https://img.shields.io/github/repo-size/salim-mrw/USB-Rubber)](https://github.com/salim-mrw/USB-Rubber)
[![Contributors](https://img.shields.io/github/contributors/salim-mrw/USB-Rubber)](https://github.com/salim-mrw/USB-Rubber/graphs/contributors)
[![GitHub Downloads](https://img.shields.io/github/downloads/salim-mrw/USB-Rubber/total)](https://github.com/salim-mrw/USB-Rubber/releases)
[![GitHub Watchers](https://img.shields.io/github/watchers/salim-mrw/USB-Rubber?style=social)](https://github.com/salim-mrw/USB-Rubber/watchers)





## Description

Arduino library allows you to send keyboard codes to the computer using simple functions, making it easy to interact with the system efficiently and quickly. This library is ideal for projects that require controlling the user interface or creating interactive applications that depend on user input.


## Installation

Clone this repo or download the ZIP and install it via Arduino IDE.


## Compatibility

This library is compatible with the following boards:

- Arduino Leonardo
- Arduino Micro
- Arduino Nano (ATmega32u4-based only)

> This library requires native USB support and works only with ATmega32u4-based boards.


## Key Table Supported

This table shows all the supported key constants provided by the usbrubber class.  
You can use these constants to simulate keystrokes using the press() function.

| Key Name | Value |
|------------------------|----------------|
| 0 Key                 | 0             |
| 1 Key                 | 1             |
| 2 Key                 | 2             |
| 3 Key                 | 3             |
| 4 Key                 | 4             |
| 5 Key                 | 5             |
| 6 Key                 | 6             |
| 7 Key                 | 7             |
| 8 Key                 | 8             |
| 9 Key                 | 9             |
| A Key                 | A             |
| B Key                 | B             |
| C Key                 | C             |
| D Key                 | D             |
| E Key                 | E             |
| F Key                 | F             |
| G Key                 | G             |
| H Key                 | H             |
| I Key                 | I             |
| J Key                 | J             |
| K Key                 | K             |
| L Key                 | L             |
| M Key                 | M             |
| N Key                 | N             |
| O Key                 | O             |
| P Key                 | P             |
| Q Key                 | Q             |
| R Key                 | R             |
| S Key                 | S             |
| T Key                 | T             |
| U Key                 | U             |
| V Key                 | V             |
| W Key                 | W             |
| X Key                 | X             |
| Y Key                 | Y             |
| Z Key                 | Z             |
| Enter Key             | ENTER          |
| Windows Key (WIN)     | WIN            |


## Available Functions

The following functions are available in the usbrubber class for interacting with the keyboard:

| Function        | Description                                                                 |
|-----------------|-----------------------------------------------------------------------------|
| begin()       | Initializes the keyboard (wraps Keyboard.begin()).                        |
| print(text)   | Sends a string of text as if typed by a keyboard.                           |
| press(key)    | Presses a single key using one of the key constants listed above.           |
| end()       | end the keyboard (wraps Keyboard.end()).                        |


## Example open POWERSHELL


```cpp
#include <usbrubber.h>

int flag;

usbrubber ur;

void setup(){

  Serial.begin(9600);
  ur.begin();
  
}

void loop(){
  flag = Serial.read();
  switch(flag){
  
    case 1:
    
    ur.press("WIN"); // FOR WIN KEY.
    ur.print("POWERSHELL"); // Write Statement POWERSHELL to open POWERSHELL window.
    ur.press("ENTER"); // FOR ENTER KEY.
    ur.end();

    break;
  }
}
```

## Citation

If you use this library in your research or project, please cite it using the following metadata:

```bibtex
@software{salim_marwan_2026_usb_rubber,
  author       = {Marwan, Salim},
  title        = {USB-Rubber},
  month        = nov,
  year         = 2026,
  publisher    = {Zenodo},
  version      = {v1.0.1},
  doi          = {10.5281/zenodo.24613929},
  url          = {https://doi.org/10.5281/zenodo.24613929}
}
```
