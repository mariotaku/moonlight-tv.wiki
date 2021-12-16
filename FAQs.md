Q: How is video latency while streaming on webOS?

A: On 1080p it's usually 30ms, and 70ms on 4K. Moonlight itself doesn't take too long to submit one video frame, so this might be the best your TV could do.

---

Q: Why I didn't get 4K120fps, instead there is only 70~90fps?

A: Moonlight can decode 4K120 if your TV supports it, but your GPU may not capable of encoding 4K120 video at full speed. You can check decode capability by dividing 1000 with (receive time + submit time), if it's more than 120 then the problem is on your host side.

---

Q: Can webOS version have surround sound?

A: Currently no. Despite [many different approaches have been tried](https://github.com/mariotaku/moonlight-tv/issues/49), it turns out none of them works on webOS. So there's only stereo on webOS at this moment.

---

Q: Can I use my favorite game controller?

A: Yes. However for many of them you'll need an adapter, please see [this page](https://github.com/mariotaku/moonlight-tv/wiki/Gamepad-Setup#webos-tv).

---

Q: Will this be available on LG Content Store?

A: Short answer: Not likely.

Long answer: Moonlight-tv is not built with LG's SDK. Instead it's built with Unofficial SDK. LG is not very positive when I reach them, they ignored my request after a few emails. But fortunately with [this desktop tool](https://github.com/webosbrew/dev-manager-desktop) installation become much easier. 