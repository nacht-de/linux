# Linux for the Samsung Galaxy Tab S9 Wi-Fi

This is the Linux kernel with my patches for the Samsung Galaxy Tab S9 Wi-Fi
(SM-X710, gts9wifi, Snapdragon 8 Gen 2). It is only for this model, not for the
5G version, the S9+ or the S9 Ultra.

The base is linux-next, next-20261221. On top are the patches that I sent to
the mailing lists, the ones that still wait for something, and three fixes
from other people. The touchscreen and camera sensor drivers here are already
a bit newer than the mails.

This is only a kernel tree. It is not a system you can install, and there are
no images here.

| Branch | What it is |
|---|---|
| `gts9wifi` | all patches for this tablet |
| `gts9wifi-boot` | the same plus two changes so that Samsung's bootloader starts it, not for upstream |

## Hardware

"In mainline" means it is in Linus' tree, checked on 26 December 2026.

| Part | State |
|---|---|
| UFS storage | in mainline, [supply fix][ufs] under review |
| microSD | in mainline |
| Wi-Fi, Bluetooth | in mainline |
| USB | in mainline, only as a device |
| Buttons, book cover switch | in mainline |
| GPU, video decoder | in mainline |
| Battery level | in mainline |
| Vibrator, rear flash LED, thermistors | in mainline |
| Audio and compute DSP | in mainline |
| Display | panel driver in mainline, [the rest][display] under review |
| Speakers | in mainline, [defconfig patch][mics] under review |
| Microphones | in mainline, [fixes][mics] under review |
| Touchscreen | [driver][touch] under review, the board patch waits for it |
| S Pen | [driver][pen] under review, the board patch waits for it |
| Rear and front camera | [sensor driver][camera] under review, the board patches wait for it |
| Rear camera focus | missing, a [driver][lens] by Erik Peterson is under review, it is not in this tree |
| Charging | missing (SM5714, SM5440) |
| USB host, USB-C detection, DisplayPort | missing (SM5714, PS5169) |
| Keyboard cover | missing |
| Motion and light sensors, compass | not tested, they are behind the audio DSP |
| Grip sensor | missing (A96T396) |
| GPS | missing, it runs on the modem DSP |
| Fingerprint reader | missing, only Samsung's secure firmware can use it |

From other people, unchanged:

- [i2c: qcom-cci: two fixes][cci] by Birk Skyum. The cameras need them, the
  first transfer after switching on can time out.
- [media: qcom: camss: buf_done fix][camss] by Wenmeng Liu. Without it the
  kernel can crash when a camera stops.

## Known problems

- There is no charger driver yet. With a USB cable the battery charges very
  slowly or not at all.
- The battery level only shows up after Samsung's Android has set up the fuel
  gauge.
- The speakers have no protection. The amplifier driver starts with the highest
  volume that Samsung uses, and Samsung only uses it with a protection
  firmware. Turn it down before you play anything.
- Sound also needs an [audio topology][topology] and a [UCM profile][ucm]. Both
  are under review.
- Pictures from the rear camera are not sharp, because nothing moves the lens
  yet. Both cameras only give raw pictures.
- If one camera sensor doesn't answer, the other one doesn't work either.
- GPU, video decoder and both DSPs need firmware that Samsung signed. It is not
  in linux-firmware and not here.

## Config

Start with the arm64 `defconfig` of this branch and add:

```
CONFIG_BATTERY_SM5714=m
CONFIG_INPUT_GPIO_VIBRA=m
CONFIG_TOUCHSCREEN_S6SY761=m
CONFIG_TOUCHSCREEN_WACOM_W9000=m
CONFIG_VIDEO_HI1337=m
```

## Patches

The patches go upstream through the kernel mailing lists, so please don't open
pull requests. For questions about a patch, reply to the mail behind the link.

[ufs]: https://lore.kernel.org/r/20261225-gts9wifi-ufs-phy-supply-v1-1-cd395795714e@dxdmail.cc
[display]: https://lore.kernel.org/r/20261225-gts9wifi-enable-display-v2-0-9753842637b4@dxdmail.cc
[mics]: https://lore.kernel.org/r/20261225-gts9wifi-microphones-v1-0-eb9857ca21d5@dxdmail.cc
[touch]: https://lore.kernel.org/r/20261224-b4-s6sy761-fts1ba90a-v2-0-f6aa24a08f4d@dxdmail.cc
[pen]: https://lore.kernel.org/r/20261108-b4-wacom-w9000-wez01-v1-0-c2b5e3466187@dxdmail.cc
[camera]: https://lore.kernel.org/r/20261226-hi1337-v1-0-0304832682ab@dxdmail.cc
[lens]: https://lore.kernel.org/r/20261224-b4-dw9808-v2-0-bd526d8a1176@enser.io
[cci]: https://lore.kernel.org/r/20261201-i2c-qcom-cci-recovery-v2-0-48042f71b624@pm.me
[camss]: https://lore.kernel.org/r/20261218-vfe-fix-v1-1-fc08a3869f4c@oss.qualcomm.com
[topology]: https://github.com/linux-msm/audioreach-topology/pull/100
[ucm]: https://github.com/alsa-project/alsa-ucm-conf/pull/974
