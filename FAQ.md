# AAP (Audio Plugins For Android) FAQ

This is an AAP documentation, explained in FAQ style.


## Basics

### What is AAP, briefly?

AAP is to realize an audio plugin format as well as its audio plugins ecosystem on Android platform.

### What are audio plugins, and what is an audio plugin format?

People use DAWs  (Digital Audio Workstation) to compose music, or record live audio performances, and so on. Audio plugins are plugins for DAWs to work as either instruments or effects (or sometimes otherwise). As long as an audio plugin software conforms to an audio plugin format, which is usually some sort of API, it can be used by any DAW that supports the format.

There are private audio plugins that are only for specific DAW(s), and publicly shared audio plugins that can be used by any DAWs that support it. AAP is latter.

### What audio plugin formats are there in the world and what are available on Android, other than AAP?

On desktop PC world, there are some popular audio plugin formats:

- VST(2 or 3) by Steinberg
- AudioUnit (AU, v2 or v3) by Apple
- CLAP by Bitwig
- Some community driven plugin formats like LV2 (popular on Linux) and WebAudioModules (Web)

AAP is the only audio plugin format on Android as of 202x (I'd say). The reason why Android does not have any audio plugin format is that those traditional ones (VST2/3, AUv2, LV2, CLAP, ...) are designed to work only on desktop OSes (we mention more about it at [the "Rationale"](#rationale) section). Apple's AUv3 is the only exception; it is designed to work on iOS. AAP stands at similar position to AUv3.

(There used to be a similar project to AAP called [AudioRoute](https://audioroute.ntrack.com/), and it has a supported DAW called n-Track Studio. But the development activity [on GitHub](https://github.com/AudioRoute/AudioRoute-SDK) has been stopped since 2021. We went far beyond that.)

### What does AAP aim as a project?

There is no audio plugin format that can be used on Android. That means, all instrument plugins and effect plugins on Android are specific to certain DAWs. We want to change that, and have Android as a viable platform for audio and music creatives.

AAP does not aim to just be a plugin format in-theory, but with the actual **plugins ecosystem** to use, to avoid typical "chicken and egg" problem on a plugin format. If your DAW or other audio app supports AAP, there will be already 30-ish plugin apps (as of 2025) with >100 plugins (or >500 plugins if we include [aap-airwindows](https://github.com/atsushieno/aap-airwindows)) that are ported from cross-platform audio plugins written in JUCE or LV2.

### What can we do with AAP right now?

AAP as of now in late 2026 is almost feature complete. We have [UAPMD](https://github.com/atsushieno/uapmd) as a reference plugin host / sequencer engine. UAPMD comes with some example projects that contain ~30 tracks of samplers, and it can play on very high-end device such as Pixel 11.

Apart from features under DAW-like environment, most notable feature would be `AudioPluginMidiDeviceService`. You can turn any AAP instrument plugin into Android MidiDeviceService using AAP. It would be impressive as you can use instruments like Sfizz, OB-Xd, Dexed, ADLplug, Odin2, Surge-XT, FigBug/Wavetable etc. as MIDI instruments. Install those AAP ports, and launch your favorite MIDI keyboard app or DAW that supports MIDI output. You can find new MIDI output devices for those instrument plugins. (Do not try JUCE based Android apps, like ZenBeats. JUCE Android MIDI support is completely broken as it treats MIDI outputs as MIDI inputs.)

### Where are AAP developer community people around?

The closest community would be `#aap` channel on Andoid Audio Dev Discord. See [the user profile](https://github.com/atsushieno/) to find those. @atsushieno is also around TAP (theaudioprogrammer) Discord too.

The GitHub repositories are the official places that handle bug reports (issues), development (pull requests), and discussions. We always welcome contributions, helps and joining development.

### Why are you working on it? Are you making money?

One of my dream is to have [generative music platform](https://atsushieno.github.io/2021/12/15/augene-ng-5.html), where audio plugins work on any environment and platform. Audio plugins are essential to music authoring. Missing audio plugin format on Android is definitely no-go.

I should probably be making money and make AAP ecosystem sustainable, but so far everything is under development and the ecosystem is not known to be usable state. It might be for some use cases.


## AAP Availability

### Are there already AAP plugins?

[There are many](https://github.com/atsushieno/aap-core/wiki/List-of-AAP-plugins-and-hosts) !

Note that ports do not try hard to get everything completely working as on desktop - we basically apply some patches to JUCE to get them working. I try not to make too many changes to make the entire ecosystem maintainable.

Starting 2026, JUCE plugin UIs got working  (it was not doable because `juce_gui_basics` does not implement Android UI embedding), which brought in a lot of useful features such as presets that are selectable only on the UI.

### Are there available DAWs and/or plugin hosts that support AAP?

Not practically usable as DAWs, but there are some stuff:

- [meteaurestudios/greenhouse](https://github.com/meteaurestudios/greenhouse) is a versatile plugin host that supports one instrument plugin and two effect plugins, with decent GUI support and easy-to-use parameter controls as well as a preset selector, as well as a recordable mini sequencer. It is dedicated to AAP.
- [atsushieno/uapmd](https://github.com/atsushieno/uapmd) is the latest development effort to build a cross-platform desktop/mobile/web audio plugin host/sequencer library and application that supports AAP natively.
  - For Android, usually [atsushieno/uapmd-kmp](https://github.com/atsushieno/uapmd-kmp) brings in better UX.
- you can experience my AAP integration to [Helio Sequencer](https://helio.fm/), a JUCE-based DAW: [aap-juce-helio](https://github.com/atsushieno/aap-juce-helio)

[Tracktion Engine](https://github.com/Tracktion/tracktion_engine/) is also known to build on Android, so there are more potential. I don't really try a lot, but [a port of their DemoRunner](https://github.com/atsushieno/aap-juce-tracktion-demo-runner) might be usable.

### Are AAP audio plugins and DAWs available on Google Play?

Starting AAP 0.11.1, we started publishing some plugins as "AAP 1.0 Preview". It is released at @atsushieno's personal account: https://play.google.com/store/apps/developer?id=atsushieno

### For those apps that are unavailable on Google Play, how can I try out AAP?

You can use [Obtainium](https://obtainium.imranr.dev/) or [ObtainX](https://bikram-agarwal.github.io/obtainx/). @atsushieno uses ObtainX with [this plugin list gist](https://gist.github.com/atsushieno/82423599808d685b215a4db233979f63) (might become outdated at any time).

They both download those plugin APKs from GitHub releases from registered repos. AAP app releases are automated and safe as much as you can read the source code. See the GitHub repo for details.

And you can of course build and install the open source AAP apps from source.

### Can't those audio plugins distributed in a single application?

Technically we can, but that would not meet the ideal state of the plugin ecosystem. With AAP, anyone can publish their plugin or DAW by themselves, not dominated by us. AAP is more like AUv3 plugins on iOS App Store (or Mac App Store).

For internal plugins, you can define and implement any plugin format you want that can work in-process and realtime-safe.

Also, you cannot really develop and bundle highly complicated synths like Surge XT, Odin2, Owmb (sample pack app), or effects like BYOD, within your DAW app. They are huge, and it is not realistic that a DAW vendor can manage all of them by themselves.

### Why don't you port Vital to AAP?

We [used have one](https://github.com/atsushieno/aap-juce-vital), but there are handful of reasons why it is not maintained:

- Vital is not open source today; the only first version has the published code. It is just like [OB-Xd](https://github.com/reales/OB-Xd) now.
- Vital is based on a fork of JUCE6 which is too old. If we simply update to the latest JUCE and apply some diffs (to comply with the fork), its text rendering gets broken.
- The OSS version does not come with any preset, even wave forms. It is part of the non-OSS versions.

Therefore, Vital is not very different from commercial desktop synths like Serum2 to us.

### Why don't you port {whatever name inserted} to AAP?

In principle: we are not your free development resource, and things we can work on are limited. @atsushieno already owns the AAP foundation itself, UAPMD as the cross-platform host+sequencer foundation and PoC app, [ktmidi](https://github.com/atsushieno/ktmidi/) for MIDI 1.0/2.0 foundation for Kotlin Multiplatform, and still not making money. It is not already sustainable.

AAP is an open plugin format. Anyone can work on their own plugin (or plugin ports). You can ask any coding AI agents to follow what the existing plugins do and build your own.

We will drive the set of maintained plugins along with our directions. You can shoot your requests but do not expect that to be accepted. It is a time-consuming work and always comes at cost.


## Characteristics

### Is AAP an application?

The entire AAP ecosystem is not a single application, but a bunch of applications.

One or more AAP plugins can be packaged and distributed as an application (apk/aab). For example, [AAP MDA-LV2](https://github.com/atsushieno/aap-lv2-mda) is distributed as an apk and contains 30+ plugins.

### Isn't AAP just a specification i.e. an API definition?  Why does AAP have to be offered as the implementation?

Before giving the actual answer, we would like to warn you - you should probably skip learning about the API in AAP, if you are just a plugin developer, or a DAW developer even. We don't intend to let you *learn* about it yet.

AAP is certainly a specification on one hand, as it defines a set of API in C header files. At the same time, the plugins has to exist as an `AudioPluginService` which is an [Android Service](https://developer.android.com/guide/components/services).

We offer `androidaudioplugin.aar` that contains the `AudioPluginService` class as well as the hosting implementation, along with C/C++ headers and implementation.

The plugin hosts (DAWs) have to function as Service clients. In theory they could be implemented totally independent of `androidaudioplugin.aar`, but both are bundled in this single aar so far.

There could be better isolation and we continuously explore that, but not a priority so far.

### Is AAP a JUCE application?

Sometimes people guess it is (as we mention JUCE a lot). **No**. we support JUCE apps _to some extent_ (as hosting format implementation for `juce_audio_plugin_client` as well as plugin wrapper implementation for `juce_audio_processors`), but AAP itself is not a JUCE application. AAP must be available under the MIT license so it will not be a JUCE application (unless their licensing model changes like vst3sdk did).

Having said that, AAP had started as an experimental JUCE project and it owes a lot of API design from it.

Our JUCE support is split into separate GitHub repository called [`aap-juce`](https://github.com/atsushieno/aap-juce).

### Doesn't JUCE itself support Android?

JUCE supports Android in general. And it might support any audio plugin format if that existed. There is no such a format on Android yet, thus there is no plugin support. Note that JUCE itself is not an audio plugin format.

A JUCE audio plugin application could be built as a Standalone module, and we make use of it on Android.

### Is AAP an LV2 application?

AAP supports LV2 in that LV2 plugins could be imported to AAP ecosystem. AAP is NOT an LV2 application in that we do not use LV2 as the underlying plugin format. aap-lv2 is certainly an LV2 application in that we use lilv (a modified version by us) for wrapping LV2 plugins built for Android.

When we want to "port" some existing audio plugin to another plugin format, we use "wrapper" technique ([lv2vst](https://github.com/x42/lv2vst), [yabridge](https://github.com/robbert-vdh/yabridge), [Ildaeil](https://github.com/DISTRHO/Ildaeil), [clap-wrapper](https://github.com/free-audio/clap-wrapper)); lots of the plugin APIs overlap their features, so they could be translated to work as if the wrapped plugin were implemented in the wrapping plugin API. [`aap-lv2`](https://github.com/atsushieno/aap-lv2) offers such a wrapper foundation. It is not a perfect solution, but it covers basic features.

### Why AAP-LV2 does not support hosting?

We just haven't investigated it. That means, we are not sure how much we could offer for LV2 hosting that wraps AAP, and gain any benefit. We are not aware of any DAW that supports LV2 *and* runs on Android (unlike JUCE apps like Helio Sequencer). It does not seem easy to port plugin hosts like [Carla](https://github.com/falkTX/Carla) to Android; @atsushieno had a quick look and quickly gave up.

### Starting JUCE 7.0, LV2 is supported. Can't we just unify everything into aap-lv2?

The answer is NO - aap-lv2 is more or less a wrapper solution that makes use of LV2 SDK (serd/sord/lilv) and the actual plugin implementation may bring in their own problems and limitations. JUCE brings in the same problems and limitations that aap-juce addresses (or tries to address). In the end, "aap-lv2 for JUCE" will result in what current aap-juce looks like.

### Is AAP an extensible plugin format?

AAP does support extensions, and it should offer extension features to preserve API compatibility. Though we keep breaking the core API and it would take a while until we finalize the API.

Also, due to the nature of host-plugin relationship in isolated processes, our extension API actually involves some implementation code. See [Technical Details](#technical-details) section to learn more about "AAPXS".

### Does AAP use Oboe?

AAP as an audio plugin format does *not* depend on Oboe. It is quite common to any audio plugin format, even including their implementation SDKs. It is because audio I/O and MIDI I/O are what DAWs deal with. Audio plugin SDKs usually deal only with binary memory stream for both audio and MIDI data. That's why typical audio plugin format API is cross platform (until they deal with GUI).

AAP default plugin manager (`androidaudioplugin-manager.aar`) and MidiDeviceService (`androidaudioplugin-midi-device-service.aar`) are different. For instance, the latter works as a MIDI output device, which generates audio outputs. Thus we make full use of Oboe there.

### Couldn't AAP be written in Rust or similar safe languages?

I (@atsushieno) dare to stick to C++ because Android NDK does not support Rust: https://github.com/android/ndk/issues/1742

## Features

### Does AAP support complicated audio buses other than stereo and mono?

AAP intends to offer audio bus configuration extension, but so far it is not implemented yet.

### Does AAP support MIDI events?

Yes, probably more than what you expect:

- AAP deals with MIDI events in MIDI 2.0 UMPs.
- AAP exposes parameters for Assignable Controllers and presets for Program Changes, and they are described in MIDI-CI AllCtrlList and ProgramList standard properties.

MIDI 1.0 stream could be translated to UMPs according to MIDI 2.0 UMP specification. You can use [atsushieno/cmidi2](https://github.com/atsushieno/cmidi2) library that supports UMP-MIDI1 bytestream translation. JUCE also provides UMP translators (note that they pull in and out the feature from the public API - it is not public as of writing this).

For MIDI-CI, we integrate [atsushieno/midicci](https://github.com/atsushieno/midicci/).

### Do you mean, AAP "maps" and consumes MIDI events for its own? Should we worry about some messages swallowed by AAP?

UMP is *the* event message structure. Parameter changes are sent as Universal SysEx8 messages, or optionally Control Changes, or Assignable Controllers (NRPNs). Presets can be selected by Program Changes too.

[Unlike VST3 MIDI CCs and program changes](https://forums.steinberg.net/t/vst3-and-midi-cc-pitfall/201879), those mappings can be disabled by each plugin so that it can receive raw UMP message as is.

### Does AAP support realtime audio processing?

The answer is going to be complicated but in short: **not now**. Because it is impossible due to platform limitation. See [Technical Details](#technical-details) section on why.

Having said that, AAP is designed to be really close to realtime safe.

### What kind of GUI does AAP support?

Since early 2023 AAP has preliminary GUI support in two ways so far:

- Web UI through `WebView` and `JavaScriptInterface`: host instantiates plugin UI, the UI controls the plugin remotely.
- Native UI through `SurfaceControlViewHost`: plugin instantiates the UI through host's requests (via GUI extension). It makes use of Android 11 API. We offer our default native UI implementation based on Jetpack Compose.

See [docs/design/GUI.md](https://github.com/atsushieno/aap-core/blob/main/docs/design/GUI.md) for details.

Note that usually audio plugin GUIs that were developed for desktop are awful on mobile platforms. You cannot really control those small knobs using fingers (your finger will hide them from your sight) and every control will be coarse. Their UI should be optimal for different form factors.

There were many things we could learn from AudioUnit V3 on iOS, not from those desktop plugin formats.

### Looks like there are many JUCE plugin ports to AAP. Can we use their GUI on AAP as the "native UI" ?

It had long been impossible until AAP v0.10.0 and aap-juce v0.7.0, but since these versions there are handful of JUCE GUI ports working.

In the official JUCE version, their GUI is usually implemented using `juce_gui_basics` module (or `juce_opengl` module or likewise), and its Android support works like that (1) it always works as `JuceActivity`, and (2) the only Activity that JUCE application runs is `JuceActivity` even if you specify otherwise on `AndroidManifest.xml` (JUCE initializer invalidates the main launcher activity and switch the current activity to its own).

To make JUCE GUI working, we had to make a handful of changes to JUCE, which fortunately did not result in some hard fork to maintain. We apply a few patches and we got them working, in general.

Note that there are many JUCE GUI components that causes troubles *as a plugin UI*: Android plugins run the GUI implementation code in its own process, and if some GUI component (including the ones within `juce_gui_basics`) tries to `addToDesktop()`, they either cause UI freezes or UI crashes. AAP-JUCE plugin UIs must be attached to the desktop via `SurfaceControlViewHost`, not to the JUCE application's global desktop handle.

### Does AAP support Web UI?

"WebView support" on audio plugins can mean a couple of things. I will split this into a few elements:

- AAP supports Web UI, alongside "native" UI. You can indicate a web resource package (zip) as its Web UI. AAP plugin hosts that support Web UI are supposed to prepare their own WebView, load the UI resources provided by the plugin as per AAP's protocol, and interact with the host using our JS API.
- Plugin SDKs such as JUCE8 offers WebView support, which runs WebView natively as the plugin UI. As long as they support WebView on Android, we show it just as a native UI. Whether their WebView works as plugin or not depends on each implementation. That's not a matter of AAP.

### How can we adopt AAP?

To build AAP plugins, there are currently 3 options:

- adopt AAP API directly: not recommended as the API itself is still not stable
- build LV2 plugin and use aap-lv2 to adopt it. Though you will have to figure out how to integrate GUI by yourself.
- build JUCE plugin and use aap-juce to adopt it. Almost fully featured (platform limitation), but it is tricky.

To build AAP hosts, there are currently 4 options:

- adopt AAP API directly: not recommended as the API itself is still not stable 
- use aap-juce: there is not a lot of experiments with it (there are aap-juce-plugin-host-cmake, aap-juce-simple-host, and aap-juce-helio, but none of them are heavily used)
- use [atsushieno/uapmd](https://github.com/atsushieno/uapmd): cross-platform API that works on desktop, mobile and web. Also uapmd-app is most frequently tested with AAP, but not like a popular API.
- use [atsushieno/aap-clap-hosting-helper](https://github.com/atsushieno/aap-clap-hosting-helper): you can build CLAP host and make slight changes where you deal with plugin factories. It is highly untested AI-slop though. Also you expect a lot of Android-specific issues that you have to resolve by yourself.

### Will there be support for AudioUnit V3 compatibility?

There is no point of supporting that for reasons:

- AUv3 is platform "native" format that totally depends on iOS platform API. AAP is the counterpart of that i.e. it is an Android "native" API (just not "platform" API).
- Your plugin is not just about DSP but also GUI. Your CocoaUI never runs on Android. Expecting that to work is technically nonsense.
- Your AUv3 can be built upon cross-platform technology like JUCE. Then aap-juce is clearly the shortest path.

## Rationale

### Why do we have to work with another audio plugin format? There are already too many!

[People are tempted to discuss like that](https://xkcd.com/927/). But none of those who state like that actually provides solution for mobile and web platforms. How can VST3, LV2, CLAP work on Android as is? You cannot load plugin's dynamic library in the host process as it is prohibited. Then your only solution with those existing formats is to publish both plugins and DAWs within one single application. It is as if only Steinberg shipped ALL audio plugins under the name of Cubasis. No one would be able to ship their plugin without approval from Steinberg. That's not a diverse ecosystem.

Apple came up with their complete answer: AUv3. It is a different plugin format than AUv2. They are incompatible. AUv3 is not a privileged solution on iOS - except for GUI overlay etc. It has to deal with isolated processes from the ground, at the cost from isolated processes. People often find it awkward, but that had to be done. It's like we cannot go back to HTTP without S. AAP is at a similar position.

IPCs bring in different design considerations compared to mere function calls/callbacks. For example, CLAP "threadpool" extension assumes that calling back and forth between host and client within realtime processing costs almost nothing. But think about the cost of those roundtrip calls on mobile platforms - they cost a lot. Basically AAP considers there should be only one IPC call for each audio processing call (details mentioned later).

Likewise, WebAudioModules would never happened if any of the existing plugin formats worked. WebCLAP is not CLAP in that there are many changes required.

In practice, when people say "we should not invent another audio plugin format", there would be three kinds of people. Here are the answers to each:

- "We don't want to build for multiple plugin formats unnecessarily" => it does not apply if there is *no* alternative format. AAP is so far the only one solution for Android. You build AAP, or you don't support Android.
- "We don't want to write code for another plugin format" => people already don't. They use multi-plugin-format exporters like JUCE, DPF, FAUST, MATLAB etc. See how CLAP plugins have been built. We offer entry slot for JUCE and LV2 (thus indirectly DPF too). You can use them to program your plugin, then build the AAP version using aap-juce or aap-lv2.
- "We don't want to depend on a plugin format that may vanish and the plugin binaries became useless" => true, though plugins with sources lived longer, and binaries would not die that soon as long as the DAWs and the plugins remain on the platform. On mobile OSes you should probably rather worry about apps vanishing from the platform due to the platform updates. arm32 is already dead, and Android 14 will be arm64-only on Arm architectures.

### Isn't Google supposed to provide such a format?

Considering that AAP is at similar position to AUv3, maybe? But note that AU is the only plugin format that the platformer designed the API. (Well, Microsoft also had DirectX plugins in the past, in case you care.) Essentially, anyone could work on such a project.

### Why are only JUCE and LV2 supported? How about VST3, or CLAP?

Because they are "the top two". As far as I have searched around GitHub repositories, JUCE is the most used audio plugin SDK by the audio plugin projects out there. LV2 is next. Of course they live in different tiers (JUCE is not a plugin format and LV2 specification is not an SDK), but from our (plugin porters') point of view, these two are the most beneficial.

[DPF](https://github.com/DISTRHO/DPF/) probably comes next. But since we already support LV2, DPF is already covered via LV2. We do have aap-lv2-dragonfly-reverb, aap-lv2-string-machine, and aap-lv2-aida-x.

There are much less audio plugin projects that are implemented in direct VST3 API. So as CLAP. While there are many people who find that CLAP is a future, they do not really implement CLAP plugins in CLAP API. (Their community has been actively trying to make it realize with clap-wrappers.)

Having said that, we are still seeking for CLAP integration on occasion, for host developers' sake. CLAP is one of the best suited plugin solutions for embedding to host apps.


## Technical details

### What do you mean by process isolation, and how is it related to AAP?

One of the latest trends on certain operating systems (like Android, iOS, or macOS), often along with the application markets, is that each application is "contained" and has explicitly limited access to the computer resources. They cannot infect on the platform e.g. they have no access to system file resources or files on other apps' space, or they cannot dynamically load (`dlopen()`, `LoadLibrary()`) other app's native executable code.

On desktop platforms, a plugin host (DAW) "instantiates" an audio plugin by loading its executable code (dynaic library). It is prohibited on modern OSes as explained above. Therefore, every interactive operation needs to be performed through some kind of IPC (inter-process communication).

AAP depends on Binder IPC and shared memory. The audio processing IPC performs without copying audio and MIDI buffers (because they are on the shared memory) so if the IPC stack works in realtime manner it could work in realtime. 

### What is Binder, and what is AIDL?

Binder is a low level IPC mechanism that resides partly in Linux Kernel internals. It is special in that the messaging involves shared memory space to send and receive arbitrary data structure (to some extent) within a machine, and involves native threads, often realtime ready, that can switch tasks seamlessly.

AIDL is the interface definition language. We have our AIDL for `AudioPluginService`. A host and a plugin interact each other based on this protocol.

Whenever our AIDL changes, the entire ecosystem gets broken and the world gets diverged between old and new. We should avoid that at all cost (but things happen until we finalize the API). We do not intend to let DAW developers and plugin developers to deal with the binder messaging directly. They are capsuled in the API in `androidaudioplugin` module (both C/C++ and Kotlin).

### Isn't Binder and AIDL obsolete? I heard that WorkManager is the modern solution

If you are an Android app developer, you would have heard like "Use WorkManager for most cases". It is probably true for Java/Kotlin app developers. We are different. We are native C/C++ developers who worry about realtime safety and performance.

Audio processing has to be done in very short cycle like <10 milliseconds for professionals. Our requirement would not be that tight, but it should not involve extraneous latency caused by the Dalvik bytecode VM (ART, for Java/Kotlin code).

As explained in the next answer to the Q, binder is capable of realtime processing at its core. Binder support is still actively developed in Android platform, and it has public native API since API Level 29, which is still somewhat new.

### Is Binder good to use for audio processing?

In short: Binder itself is, but we cannot benefit from it, at least yet.

More sophisticated answer:

Binder after Android 8.0 is implemented to work in realtime manner. However, Binder does not support realtime processing for general application, while it is technically possible(!). There is a bit more detailed description on [AOSP website](https://source.android.com/docs/core/architecture/hidl/binder-ipc#rt-priority). Their audio related services could benefit from it, but our apps that depend on framework `/dev/binder` cannot.

When a Binder IPC is not realtime safe, it involves a lot of mutexes, which means no-go for realtime audio.

We could discuss with Google to open some opportunity to it. But we would need more PoC product first.

### Why does AAP choose MIDI 2.0 as the event protocol?

One of the implicit principles in AAP is "whenever a standard exists and is useful, prefer using it". MIDI 1.0 was too rough for modern audio plugin processing, but MIDI 2.0 UMP (Universal MIDI Packet) is fairly good. Many UMP messages come with 32-bit data, namely in Control Changes, Registered and Assignable Controllers (RPNs and NRPNs in MIDI 1.0), key pressures (both channel and poly), and Pitch Bend (both channel and per-note). Ultimately we use System Exclusive messages for controlling parameters, but being capable of processing UMPs directly, we would not even need MIDI mappings that each DAW somehow manages (sometimes even plugin format involves; CLAP).

Having said that, I still find Assignable Controllers do not perfectly meet plugin parameters requirement in that the maximum number of parameter ID is limited *only* to 14-bits. Some desktop plugin parameters go beyond that.

### What is AAPXS, and why do we need them?

AAPXS stands for "AAP eXtension Service". Unlike typical desktop audio plugin formats, we have to deal with some sort of mediator between host and plugin. `AudioPluginService` is one part of it.

Audio plugin extensibility is usually achieved in the form of dynamically loadable extension functions. But as we have discussed earlier, Android host cannot load plugin code dynamically, as well as plugins are unable to invoke host functions by pointer. Therefore, as explained earlier, we use IPC instead.

Extensions have to be implemented like binder messages. It is based on `extension()` service method in our AudioPluginService AIDL, and it only passes shared memory for request body and response body, indicated by the "opcode". We serialize and deserialize the request and the response on both sides.

AAPXS involves some implementation code, unlike extension API in other plugin formats, to implement these serialization parts that every plugin developer and host developer should not deal with by themselves.

### Why don't you design and implement AAPXS based on Protocol Buffers, or AIDL?

It feels like we are inventing another wheel for serialization format in AAPXS. It is true in a sense, but since it is not that complicated, it should not be of a lot of problem. It is rather problematic to incorporate protocol buffer library into `libandroidaudioplugin.so`.

AIDL is good for protocols where all plugins and hosts implement everything, or it is okay if we can implement different Services for each AIDL. Apparently the latter is not true for AAP - there should not be too many IPC connections. If we define all extensibility in AIDL, that would mean every DAW and plugin needs to update the implementation whenever a new extension API appears (and not all extensions are "official"). They would work without missing service methods support, but the AIDL will be kept updated frequently and it will mess implementing service or your binder proxy. And most importantly, it will break the ABI.

### Why do we have to export plugin metadata as in XML? Couldn't you choose better data format like JSON?

The answer is twofolds. We provide plugin metadata as Android Service metadata. It can be queried by `PackageManager.queryIntentServices()`. It returns the XML metadata content that is referenced from `AndroidManifest.xml` without instantiating the plugin.

If we decided to let each AAP plugin to return metadata by code, it would have been required to instantiate each plugin (or plugin factory, like what CLAP does) and that prevents fast plugin scanning. VST3 had similar slow scanning problem until 3.7.6, and then it started to support metadata in JSON (opt-in feature).

And interestingly XML is the only format Android system allows to return the metadata content. We cannot choose JSON etc. for that reason. The acceptable content size seems to keep shrinking, so at some stage we might have to remove some parts from `aap_metadata.xml` (e.g. `<parameters>` are already optional and can be dynamically populated in code), but the basic policy to provide metadata with XML won't change.

A followup: Android 31 had introduced `<resource>` alongside `<meta-data>` in `<service>` declaration. Our `minSdk` is 29 (and 30 if you expect in-plugin-process GUI), so we keep using XML. Adopting JSON is not good enough to drop API Level < 31.

### What is SurfaceControlViewHost and how does that matter on GUI support?

[`SurfaceControlViewHost`](https://developer.android.com/reference/android/view/SurfaceControlViewHost) is a (somewhat) new API in Android 11 that lets an application to serve its own UI hosted by another application. It makes use of `SurfaceView` at "client" side whose content can be transmitted via Binder connection. For more details, [this blog post](https://commonsware.com/blog/2020/03/27/peek-surfacecontrolviewhost-android-r.html) would help you understand it well. 

Before we adopt this SurfaceControlViewHost, we implemented GUI based on SystemAlertWindow. But it is not a recommended practice and involves users' special permissions (like IME applications or Facebook Messenger chat head).

### Is there any limitation on the native GUI support?

The most notable thing is that it cannot support IME on Android version 14 or earlier. Note that this means there will be NO text input support in ANY language, not just CJKV. It is kind of technical limitation that even Google Android platform developers cannot handle.

There can be other limitations, but we need more feedbacks from users and plugin developers.