# AU37x CarPlay audio: test and implementation plan

22 December 2026 · MHI2\_ER\_AU37x\_P5089\_MU1326 · B&O amp EV\_AMPMST16C9Gen2ALPI

## Goal and current position

The goal is Apple Music over CarPlay in native 5.1 (Dolby Atmos tracks) on the B&O system, with stereo tracks still playing correctly. Upmixing stereo is optional and comes later. Spotify is out of scope.

Nothing here has been proven on this car. The closest result is a K3346 (Tegra3) report of working but buggy 5.1 by @joeyQuery in [issue #14](https://github.com/ProManiFest2122/mhi2-k3346-carplay-vc/issues/14), with no published code. [PR #3](https://github.com/ProManiFest2122/mhi2-k3346-carplay-vc/pull/3) by @yety-ua (discussed in [issue #4](https://github.com/ProManiFest2122/mhi2-k3346-carplay-vc/issues/4)) has source, but it is disabled and untested in a live CarPlay session.

## What we can likely reuse

| Piece | Source | How we use it | Risk on this car |
| --- | --- | --- | --- |
| NVIDIA audio output (`nvidia_pcm_sink`) | [PR #3](https://github.com/ProManiFest2122/mhi2-k3346-carplay-vc/pull/3) `prototype/`, @yety-ua | Base for 6-channel output | Written for K3346; MPL device and private offsets need checking |
| AAC decoder bridge (FDK) | [PR #3](https://github.com/ProManiFest2122/mhi2-k3346-carplay-vc/pull/3), @yety-ua | Stereo Apple Music tracks, if Cinemo is absent | Low to medium |
| 44.1 to 48 kHz resampler | [PR #3](https://github.com/ProManiFest2122/mhi2-k3346-carplay-vc/pull/3), @yety-ua | 44.1k AAC | Low |
| Export map and config merge script | [PR #3](https://github.com/ProManiFest2122/mhi2-k3346-carplay-vc/pull/3) `scripts/`, `mib-hook/`, @yety-ua | Coexist with the [AU37x hook](https://github.com/chefranov/mhi2-au37x-carplay) by @chefranov | Merge order must suit his uninstaller |
| Type-103 receiver: negotiation, decrypt, flush, feedback clock | [`hook/audio/`](https://github.com/maxim-smirnov/mhi2-carplay-cluster/tree/main/hook/audio), @maxim-smirnov | Core of the Apple Music path | Medium; must be tied to AU37x `libairplay` |
| APAC decoder | [`apac_decoder/`](https://github.com/maxim-smirnov/mhi2-carplay-cluster/tree/main/apac_decoder), @maxim-smirnov | 5.1 and Atmos tracks | Built for ARMv7 QNX; speed on Tegra3 unmeasured |
| Channel reorder and 5.1.2 fold | [`spatial_downmix.c`](https://github.com/maxim-smirnov/mhi2-carplay-cluster/blob/main/hook/audio/spatial_downmix.c), @maxim-smirnov | Output order L R C LFE Ls Rs | Low |
| Call, Siri and lock-screen handling | [`CALL_AND_SIRI_ROUTING.md`](https://github.com/maxim-smirnov/mhi2-carplay-cluster/blob/main/docs/audio/CALL_AND_SIRI_ROUTING.md), [`BUFFERED_PLAYBACK_LIFECYCLE.md`](https://github.com/maxim-smirnov/mhi2-carplay-cluster/blob/main/docs/audio/BUFFERED_PLAYBACK_LIFECYCLE.md), @maxim-smirnov | Design reference | Medium to high |
| Scene upmix | [MHI2Q repo](https://github.com/maxim-smirnov/mhi2-carplay-cluster) @maxim-smirnov and [PR #3](https://github.com/ProManiFest2122/mhi2-k3346-carplay-vc/pull/3) @yety-ua | Optional, last | CPU heavy alongside cluster video |
| `deva-ctrl-qc` patch, CSD and LPASS fixes | [MHI2Q repo](https://github.com/maxim-smirnov/mhi2-carplay-cluster), @maxim-smirnov | Not used | Qualcomm only |
| Amp and SHARC research | [`VIRTUAL_CABIN_AND_AMP_RE.md`](https://github.com/maxim-smirnov/mhi2-carplay-cluster/blob/main/docs/audio/VIRTUAL_CABIN_AND_AMP_RE.md), @maxim-smirnov | Background | Studies C2 amp; yours is C9. No flashing |

The [MHI2Q repo](https://github.com/maxim-smirnov/mhi2-carplay-cluster) (@maxim-smirnov) and [PR #3](https://github.com/ProManiFest2122/mhi2-k3346-carplay-vc/pull/3) (@yety-ua) are GPL-3.0-or-later, so anything we distribute that includes their code must be too. The [licence on the AU37x repo](https://github.com/chefranov/mhi2-au37x-carplay/blob/main/LICENSE) (@chefranov) does not allow distributing modified or reverse-engineered derivatives of his work. Keep audio as a separate library.

## Who and what we need

| Who | What to ask for | Why | Blocks |
| --- | --- | --- | --- |
| @joeyQuery ([issue #14](https://github.com/ProManiFest2122/mhi2-k3346-carplay-vc/issues/14)) | Source or binary, train, amp type, `createMetadata` offsets, how the audio handle is shared | Only reported working Tegra 5.1 | Nothing, but saves the most time |
| @yety-ua ([PR #3](https://github.com/ProManiFest2122/mhi2-k3346-carplay-vc/pull/3)) | Car test kits and logs, installer ZIPs, any newer work | Has car-measured Tegra audio routing | Nothing |
| @chefranov ([AU37x repo](https://github.com/chefranov/mhi2-au37x-carplay)) | Hook source or a supported way to chain audio; what his wireless hook does with audio | Two hooks share the same calls | Wireless phase |
| @maxim-smirnov / @luka-dev ([MHI2Q repo](https://github.com/maxim-smirnov/mhi2-carplay-cluster)) | Advice on building the APAC decoder for Tegra3; view on the C9 amp | Atmos decoding | Nothing |
| @ProManiFest2122 ([K3346 repo](https://github.com/ProManiFest2122/mhi2-k3346-carplay-vc)) | Whether 5.1 work has started on K3346 | Avoid duplicate effort | Nothing |

Message for @joeyQuery:

> Hi @joeyQuery, I’m working on CarPlay 5.1 for Apple Music on MHI2\_ER\_AU37x\_P5089 (Tegra, external B&O amp). Your [issue #14](https://github.com/ProManiFest2122/mhi2-k3346-carplay-vc/issues/14) is the closest working result I’ve found. Could you share your hook source or binary, your amp type, the createMetadata field offsets, and how you handle the mpl5 handle? I don’t need Spotify, and I’m happy to send back test results.

Message for @chefranov:

> Hi @chefranov, I run your [AU37x mod](https://github.com/chefranov/mhi2-au37x-carplay) on P5089 and want to add CarPlay 5.1 audio as a separate LD\_PRELOAD library. Would you share the hook source, or tell me which AirPlay calls it intercepts and whether it chains to the next library? I won’t modify or redistribute your binaries.

### Equipment

- The car, stationary, with a battery maintainer for long sessions. A bench unit can test loading and logs, but not the B&O speakers.
- A laptop with SSH, plus the car’s Wi-Fi or a supported USB Ethernet adapter (a D-Link DUB-E100 is the usual choice; an AX88179 did not work for @yety-ua in [PR #3](https://github.com/ProManiFest2122/mhi2-k3346-carplay-vc/pull/3)).
- An iPhone with Apple Music (Dolby Atmos set to Always On) and a USB cable.
- An M.I.B. SD card with the [uninstall package](https://github.com/chefranov/mhi2-au37x-carplay/releases) from @chefranov ready.

## Safety rules

- Phases 0 and 1 only read the unit, apart from temporary files in `/tmp`.
- Start every speaker test at low volume.
- Change one thing per install, and keep the file it replaces.
- Do not flash the amp or RCC, and do not patch audio drivers.
- Read the [recovery guide](https://github.com/chefranov/mhi2-au37x-carplay/wiki/Troubleshooting#recovery) before the first change.

## Phase 0: connect and collect

Run on the laptop (macOS or Linux):

```sh
export HU=root@172.16.250.248   # use your unit's address
ssh $HU 'uname -a'
```

If SSH refuses to negotiate, add these options: `-oHostKeyAlgorithms=+ssh-rsa -oPubkeyAcceptedAlgorithms=+ssh-rsa -oKexAlgorithms=+diffie-hellman-group14-sha1 -c aes128-cbc -m hmac-sha1`.

Identity and amp coding (both reads):

```sh
ssh $HU 'cat /net/rcc/mnt/efs-persist/SWDL/CachedTrain.txt'
ssh $HU 'on -f rcc /net/rcc/usr/apps/modifyE2P r fc 1'
```

Expect the P5089 train, and probably `02` (external amp) from the second. If it hangs, press Ctrl+C and note it.

Find the audio files:

```sh
ssh $HU 'ls -l /mnt/app/eso/bin/apps/dio_manager /mnt/app/armle/lib/dll/deva* /mnt/app/armle/sbin/nvaudio* /armle/sbin/nvaudio*'
ssh $HU 'ls -l /eso/lib/libairplay* /mnt/app/eso/lib/libairplay* /mnt/app/armle/lib/libairplay* /mnt/app/armle/usr/lib/libairplay*'
ssh $HU 'ls -l /eso/lib/libNme* /mnt/app/eso/lib/libNme* /mnt/app/armle/usr/lib/libNme* /mnt/app/armle/lib/libnvaudio* /mnt/app/armle/usr/lib/libnvaudio*'
```

“No such file” lines are normal. `libNme*` present means Cinemo may be usable for AAC.

Back up what we will analyse. Add the `libairplay`, `libnvaudio` and audio driver paths found above to the list:

```sh
mkdir -p au37x-backup && cd au37x-backup
for f in /mnt/app/eso/bin/apps/dio_manager \
         /mnt/system/etc/eso/production/smartphone_integrator.json \
         /etc/eso/production/dio_manager.json \
         /mnt/app/eso/hmi/lib/libcarplay_hook.so; do
  scp -O $HU:$f .
done
shasum -a 256 * > SHA256SUMS
```

These are firmware files: keep them private and out of any public repo.

Baseline logs. Start Apple Music over a cable with wireless switched off, play an Atmos track for 30 seconds, then run:

```sh
ssh $HU 'sloginfo' > baseline-mmx.log
ssh $HU 'on -f rcc sloginfo' > baseline-rcc.log
ssh $HU 'pidin -p dio_manager mem' > baseline-dio-libs.txt
grep -iE 'mpl|SET_ROUTE|TDM|airplay|channels' baseline-mmx.log | tail -80
grep -iE 'AC:connect|DTCP' baseline-rcc.log | tail -40
```

**Pass:** we know the train, amp coding, library paths, which audio device CarPlay opens (K3346 uses MPL5) and which sink the RCC connects.

## Phase 1: do six channels reach the B&O amp?

This is the main go/no-go test. Create the test file on the laptop. It plays one channel at a time at -30 dBFS:

```sh
cat > onehot.py <<'EOF'
import math, struct, wave
rate, amp = 48000, 1036
w = wave.open('onehot6.wav', 'wb')
w.setnchannels(6); w.setsampwidth(2); w.setframerate(rate)
for ch in range(6):
    hz = 70 if ch == 3 else 800
    for n in range(rate * 3):
        s = int(amp * math.sin(2 * math.pi * hz * n / rate)) if n < rate * 2 else 0
        w.writeframes(struct.pack('<6h', *[s if i == ch else 0 for i in range(6)]))
w.close()
EOF
python3 onehot.py
scp -O onehot6.wav $HU:/tmp/
```

On the unit, select Bluetooth audio and pause it, so a media source is active but idle. Then:

```sh
ssh $HU 'nvaudio_play -d MPL1 /tmp/onehot6.wav'
ssh $HU 'sloginfo' > onehot-mmx.log
ssh $HU 'on -f rcc sloginfo' > onehot-rcc.log
ssh $HU 'rm /tmp/onehot6.wav'
```

If `nvaudio_play` is not found, use the full path from phase 0. If nothing is audible, raise the volume one step at a time and repeat.

| Order | Expected speaker | Heard |
| --- | --- | --- |
| 1 | Front left |  |
| 2 | Front right |  |
| 3 | Centre |  |
| 4 | Subwoofer (may be silent) |  |
| 5 | Surround left |  |
| 6 | Surround right |  |

- **Pass:** 1, 2, 3, 5 and 6 come from distinct correct places. The K3346 internal-amp car of @yety-ua ([PR #3](https://github.com/ProManiFest2122/mhi2-k3346-carplay-vc/pull/3)) got this result, with channel 4 silent.
- **Only front left and right:** the amp is probably receiving a stereo stream or declaration. Continue to phase 3 before concluding anything.
- **Silent:** check the logs for the route. Writing to MPL5 outside a CarPlay session is expected to fail.

## Phase 2: log-only hook

This library has to be written first. It logs and passes through: `/info`, session setup and teardown, audio device open, write sizes and `createMetadata`. It changes no audio.

Requirements:

- Chain with `dlsym(RTLD_NEXT)` and export only the intercepted symbols.
- Log to `/tmp/au37x_audio.log`.
- Do nothing if `/mnt/app/root/audio/disable` exists.

Install (only once the library has been built and checked):

```sh
CFG=/mnt/system/etc/eso/production/smartphone_integrator.json
ssh $HU 'mount -uw /mnt/app; mount -uw /mnt/system; mkdir -p /mnt/app/root/audio'
ssh $HU "cp -p $CFG $CFG.pre-audio"
scp -O libau37x_audio.so $HU:/mnt/app/root/audio/
ssh $HU 'chmod 755 /mnt/app/root/audio/libau37x_audio.so'
scp -O $HU:$CFG cfg.json
```

In `cfg.json`, change only the CarPlay preload entry, with the audio library first:

```
LD_PRELOAD=/mnt/app/root/audio/libau37x_audio.so:/mnt/app/eso/hmi/lib/libcarplay_hook.so
```

Then upload it and reboot:

```sh
scp -O cfg.json $HU:$CFG.new
ssh $HU "chmod 755 $CFG.new && mv $CFG.new $CFG && sync"
ssh $HU 'on -f rcc /usr/apps/mib2_ioc_flash reboot'
```

Verify:

```sh
ssh $HU 'pidin -p dio_manager mem'      # both libraries should be listed
ssh $HU 'cat /tmp/au37x_audio.log'
```

Roll back:

```sh
ssh $HU "mount -uw /mnt/system; cp -p $CFG.pre-audio $CFG; sync"
ssh $HU 'on -f rcc /usr/apps/mib2_ioc_flash reboot'
```

Rerunning the [installer](https://github.com/chefranov/mhi2-au37x-carplay/blob/main/install.sh) from @chefranov should leave the combined line alone, and his uninstaller should remove both entries. This comes from reading his scripts and is untested.

**Pass:** CarPlay, the cluster map and Siri behave as before, and the log shows the call order.

## Phases 3 to 7: build up the audio path

Each phase is a new build of the audio library, installed by copying over the old one and rebooting.

| Phase | Change | Test | Pass when |
| --- | --- | --- | --- |
| 3 | Stock CarPlay stream sent as 6ch: `L,R,0,0,0,0`, declared as 6 channels | Music, then one-channel-at-a-time through CarPlay | Each channel lands correctly, correct pitch and speed |
| 4 | Offer type-103, decode AAC stereo to front left and right | Apple Music stereo tracks, skip, seek, pause | Phone uses type-103; 30 minutes with no dropouts |
| 5 | Add APAC 5.1 | Atmos tracks, mixed stereo and Atmos playlist | Surround content in rears; track changes are clean |
| 6 | Calls, Siri, navigation prompts, lock screen, reconnect | Full checklist below | No lost audio and no need to reboot |
| 7 | Wireless, then optional upmix | Repeat 4 to 6 over Wi-Fi | Same results; CPU has headroom with cluster map on |

Collect after every run:

```sh
RUN=run-$(date +%Y%m%d-%H%M); mkdir $RUN
ssh $HU 'cat /tmp/au37x_audio.log' > $RUN/hook.log
ssh $HU 'sloginfo' > $RUN/mmx.log
ssh $HU 'on -f rcc sloginfo' > $RUN/rcc.log
ssh $HU 'pidin ar' > $RUN/processes.txt
```

Logs are lost at reboot, and can contain phone numbers and contact names. Scrub them before sharing. For CPU load, run `ssh -t $HU top` during playback with the cluster map showing.

## Regression checklist

- [ ] Apple Music stereo track
- [ ] Apple Music Atmos track
- [ ] Skip and seek repeatedly
- [ ] Pause for 5 minutes, then resume
- [ ] Lock and unlock the phone
- [ ] Incoming and outgoing call during music
- [ ] Siri during music
- [ ] Navigation prompt during music
- [ ] Switch to radio and back
- [ ] Unplug and replug
- [ ] Ignition off and on
- [ ] 45 minute drive-length run with cluster map and route guidance
- [ ] Bluetooth, radio and parking sensor sounds still normal

## Decision points

| Result | Next step |
| --- | --- |
| Phase 1 and 3 give six channels | Carry on to type-103 |
| Stereo only after phase 3 | Compare RCC sink and `createMetadata` logs; get the offsets from @joeyQuery ([issue #14](https://github.com/ProManiFest2122/mhi2-k3346-carplay-vc/issues/14)). An RCC change is a separate risk decision and not part of this plan |
| Phone never uses type-103 | Check the `/info` reply against [`BUFFERED_AUDIO_PATH.md`](https://github.com/maxim-smirnov/mhi2-carplay-cluster/blob/main/docs/audio/BUFFERED_AUDIO_PATH.md) by @maxim-smirnov and both hooks’ order |
| APAC decode too slow | Keep AAC stereo and consider the upmix instead |

## What to do first

1. Send the @joeyQuery and @chefranov messages.
2. Run phase 0 and keep the backups and logs.
3. Run phase 1.
4. Use those results to write the phase 2 log-only hook.
