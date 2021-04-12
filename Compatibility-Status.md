# Table of Tested Devices / OSes

## webOS TV

If Moonlight didn't crash upon opening, go to Settings > About to find webOS version. Or follow LG's instruction 
([Source](http://webostv.developer.lge.com/common-page/faqs/general-how-check-platform-version-my-tv/)):

> In LG Smart+ TV, go to Settings > Quick Settings > General > About this TV > webOS TV Version.


| Model       | webOS version | Audio   | Video       | Input           | Max Resolution | Note                                         |
| ----------- | ------------- | ------- | ----------- | --------------- | -------------- | -------------------------------------------- |
| 55SM8100PJB | 4.9.0-53802   | Working | Working     | Gamepad, Remote | 4K@60fps       | Development target device                    |
| 32LX6900PJA | 5.2.0-2506    | Working | Working     | Gamepad, Remote | 1080p@60fps    | Development target device                    |
| 55SJ810V-ZA | 3.8.0-61115   | Working | Working     |                 | 1080p@60fps    | See [#11](/mariotaku/moonlight-tv/issues/11) |
| 43UH668V-ZA | 3.3.4-4220    | Working | Working     | Gamepad, Remote | 4K@30fps       | See [#13](/mariotaku/moonlight-tv/issues/13) |
| OLED55GX6LA | 5.2.0-290904  | Working | Not working |                 | -              | See [#14](/mariotaku/moonlight-tv/issues/14) |
| OLED65B6V-Z | 3.3.5-4323    | Working | Working     | Gamepad, Remote | 1080p@60fps    | See [#16](/mariotaku/moonlight-tv/issues/16) |
| OLED65C9PUA | 4.9.0         | Working | Working     | Gamepad, Remote | 4K@60fps       | See [#23](/mariotaku/moonlight-tv/issues/23) |
| OLED65E6    | 3.x?          | Working | Working     | Gamepad, Remote | 4K@60fps       | See [#24](/mariotaku/moonlight-tv/issues/24) |
| 49UN7100PSA | 3.4           | Working | Working     | Gamepad, Remote | 1080p@60fps    | See [#31](/mariotaku/moonlight-tv/issues/31) |

## Computers

| OS           | Audio   | Video         | Input   | Note |
| ------------ | ------- | ------------- | ------- | ---- |
| Debian 10    | Working | Software Only | Working |      |
| macOS 11.0.1 | Working | Software Only | Working |      |

## Embedded Devices
| Device         | OS       | Audio   | Video   | Input   | Note |
| -------------- | -------- | ------- | ------- | ------- | ---- |
| Raspberry Pi 3 | Raspbian | Working | Working | Working |      |

# Contribution

To report compatibility status of your device, create an issue [here](/mariotaku/moonlight-tv/issues/new/choose)