## Supported Devices

* RME Fireface 802
* RME Fireface UCX
* RME Fireface UCX II
* RME Fireface UFX
* RME Fireface UFX II
* RME Fireface UFX III
* RME Fireface UFX+

## Device Documentation

> [!NOTE] 
> Most of the device documentation is outdated. Feel free to ask me directly for current state.  

### [Fireface 802](Fireface-802)
Based on findings from [@michaelfourney](https://github.com/michaelforney) and myself.

For more details, please see https://github.com/michaelforney/oscmix/issues/4

### [Fireface UFX](Fireface-UFX)
Based on contrib of [@ibanman555](https://github.com/ibanman555) and my findings. 

[mentioned in this issue](https://github.com/huddx01/oscmix/issues/21)

Not final yet - Registers (like DUREC, hardware, clock etc) are guessed and may need further investigation/verification.

### [Fireface UFX II](Fireface-UFX-II)
Based on @michaelfourney's [wiki](https://github.com/michaelforney/oscmix/wiki/Fireface-UFX-II)

Seems, some registers (like DUREC) are missing.

### [Fireface UFX III](Fireface-UFX-III)
Based on my personal findings.

For more details, please see https://github.com/michaelforney/oscmix/issues/19

### [Fireface UFX+](Fireface-UFX-)

[@wohali](https://github.com/wohali) and [@Sojuzstudio](https://github.com/Sojuzstudio) contributed a lots of details. Thanks a lot!

So I just summarized it as good as I could here. 

Not final yet - Registers (like DUREC, etc) are guessed and others may need further investigation/verification.

See [Fireface UFX+ Support](https://github.com/huddx01/oscmix/issues/24) issue for details.

Based on findings from [@michaelfourney](https://github.com/michaelforney)'s [Wiki](https://github.com/michaelforney/oscmix/wiki/Fireface-UFX-).

### Further Information
https://github.com/michaelforney/oscmix/wiki

---

## oscmixQt

### [oscmixQt Documentation](oscmixQt)

Current state of the oscmixQt application doc.
 
---

## OSC APIs

### [oscmix OSC API](oscmix-OSC-API)
> [!WARNING]
> The oscmix OSC API is outdated and kept for reference. It will be updated with publish of upcoming v2.x release.

The (old) native API exposed by oscmix to OSC clients.

- [API Reference](oscmix-OSC-API)

### [TotalMix FX 2.1x and OSC API](TotalMix-FX-OSC-API)

RME introduced Global OSC support in TotalMix FX 2.1x.
See RME's official links to latest TM version and its API as reference below.

- [RME TotalMix FX 2.1 Thread](https://forum.rme-audio.de/viewtopic.php?id=43485)
- [RME Global OSC Protocol (currently beta 2)](https://www.rme-audio.de/downloads/globalosc_protocol_b2.zip)
