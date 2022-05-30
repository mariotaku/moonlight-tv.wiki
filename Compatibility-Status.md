# Table of Tested Devices / OSes

## webOS TV

If Moonlight didn't crash upon opening, go to Settings > About to find webOS version. Or follow LG's instruction 
([Source](http://webostv.developer.lge.com/common-page/faqs/general-how-check-platform-version-my-tv/)):

> In LG Smart+ TV, go to Settings > Quick Settings > General > About this TV > webOS TV Version.

**Compatibility status for each device has been removed, as there are too many. Now left with system compatibility status**

### General Compatibility Status by webOS Version

| webOS Version | NDL                                           | SMP     | NetCast Legacy | H265      | HDR       |
| ------------- | --------------------------------------------- | ------- | -------------- | --------- | --------- |
| 1.x.x         | No                                            | No      | Yes            | No        | No        |
| 2.x.x         | No                                            | No      | Yes            | No        | No        |
| 3.x.x         | No                                            | Yes     | Yes            | No        | No        |
| 4.3.0         | [Broken?](/mariotaku/moonlight-tv/issues/35)  | Unknown | Unknown        | Unknown   | Unknown   |
| 4.x.x         | Yes                                           | Yes     | Yes            | SMP       | SMP       |
| 5.x.x         | Yes                                           | Yes     | No             | NDL & SMP | NDL & SMP |
| 6.x.x         | Yes                                           | Yes     | No             | NDL & SMP | NDL & SMP |
| 7.x.x         | ?                                             | ?       | ?              | ?         | ?         |

### Device with Issues

| Model       | Firmware | OS    | Audio       | Video       | Input   | Note                                                |
| ----------- | -------- | ----- | ----------- | ----------- | ------- | --------------------------------------------------- |
| 32LK540BPSA | 05.30.11 | ?     | Working     | Not working | Working | See [#35](/mariotaku/moonlight-tv/issues/35)        |
| OLED55C7T   | 06.00.05 | 3.9.0 | Not working | Working     | Working | See [#67](/mariotaku/moonlight-tv/issues/67)        |
| SK8100PLA   | 05.30.11 | ?     | Working     | Not working | Working | Similar to [#35](/mariotaku/moonlight-tv/issues/35) |

## Computers

| OS           | Audio   | Video         | Input   | Note |
| ------------ | ------- | ------------- | ------- | ---- |
| Debian 10    | Working | Software Only | Working |      |
| macOS 11.0.1 | Working | Software Only | Working |      |
| Windows      | Working | Software Only | Working |      |

## Embedded Devices
| Device         | OS       | Audio   | Video   | Input   | Note |
| -------------- | -------- | ------- | ------- | ------- | ---- |
| Raspberry Pi 3 | Raspbian | Working | Working | Working |      |
| Raspberry Pi 4 | Raspbian | Working | Working | Working |      |

# Contribution

To report compatibility issue of your device, create an issue [here](/mariotaku/moonlight-tv/issues/new/choose)