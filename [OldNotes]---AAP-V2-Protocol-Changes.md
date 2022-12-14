
## Rationale

AAP is going to support decent parameter changes with unified MIDI2 input events. It is a paradigm shift from traditional LV2 port to LV2 Atom or CLAP unified events.

There are handful of reasons to make this change, but namely:

- The existing parameter changes were supported via ports, and a port can come up with unfixed length of buffers. It is not quite effective. It was okay when parameters were like 10..20,  but now plugin parameters can be hundreds.
- To resolve that issue, most of the plugins support parameters via unified parameter change event port. LV2 has Atom. CLAP defines its own as well as MIDI1/MIDI2 events. VST3 does not define event queues, but it defines callable parameter change events by its own.
- The traditional AAP implementation only dealt with MIDI 1.0 compatibility inputs, and it has (kind of) achieved sample-accurate input events based on SMF-like time designation (7-bit encoded length). But audio plugin parameters are usually 32-bit float (even 64-bit double sometimes). They do not fit into traditional MIDI 1.0 7-bit land. It is also quite complicated to "unify" multiple sequences of MIDI1 input events when there is a DAW sequencer and also MIDI keyboard inputs at the same time.

AAP uses MIDI 2.0 UMPs, it reuses the standard technology, compared to other technology like LV2 Atom or CLAP events. Parameter changs are sent as MIDI 2.0 Assignable Controllers.

## Breaking Changes

This change leads to the new V2 protocol because it breaks plugin compatibility. AAPs that implement V1 is fundamentally incompatible with V2, and therefore they are not returns for V2 plugin queries (and vice versa).

The details:

- "midi" 1.0 ports will not be supported. There will be only "midi2" ports. They only accept UMPs. V1 protocol supported both MIDI1 and MIDI2, and they could be switeched to each other using MIDI-CI Set New Protocol. It will be gone.
- Plugins that implemented MIDI1 protocol have to rewrite MIDI event processing part based on UMPs. UMPs can be translated to MIDI1 stream and @atsushieno offers that functionality as "cmidi2" library, so it should not be a big deal.
- aap-lv2 plugin developers should not have to deal with the changes. aap-lv2 developers (@atsushieno) have to deal with it. That is going to be ABI breakage.

## AAP-LV2 implementation

- aap-lv2 plugins only support MIDI1 events via Atom Sequence, so aap-lv2 has to rewrite its `process` function part to translate UMPs to MIDI1 events (already done).

### aap_metadata mappings

- In aap-lv2-metadata-importer LV2 control ports are not directly mapped to AAP `<port>`s anymore. They are instead mapped to `<parameter>`s.
- Port mappings between AAP ports and LV2 ports: they used to be simple (just one by one, same index), but now that not all LV2 ports have a corresponding LV2 port and the mapping are not obvious, there should be some explicit mapping information. Though there is no explicit way to indicate the LV2 port index in AAP port (they are not indexed anymore).
  - An audio port is mapped to a `<port>` element. Control port is mapped to a `<parameter>` element.
  - Regardless of what `.ttl` defines, `aap-import-lv2-metadata` will ALWAYS generate `midi2` `<port>` elements, one for input, another for output.
  - An atom port that accepts either LV2 `midi` or LV2 `patch` will receive inputs from `midi2` input port, and those ports that send `midi` or `patch` Atom messages will redirect the ouputs from `midi2` output port. 
  - `aap-import-lv2-metadata` iterates all ports in the order by `index`, then occurrence order in the `.ttl`, and generates those XML elements described above. There will be no implicit port that are not declared in AAP-LV2 world. `androidaudioplugin-lv2` populates ports instances.

### ports and events mappings on instance

- Those LV2 port that accepts MIDI inputs will be assigned an internal buffer.
- Those LV2 port that accepts Patch inputs will be assigned an internal buffer, if different from above.
- For each AAP MIDI2 input,
  - MIDI2 Assignable Controller is a parameter change, so it is either (1) translated to an Lv2 `patch` event if an `atom` input port that accepts it exists, or (2) the input to those control ports (already done, but unverified).
  - Other MIDI2 message is translated to an LV2 `midi` event if an `atom` input port that accept it exists. Otherwise, ignored.

## AAP-JUCE implementation

- aap-juce plugin developers should not have to deal with the changes. aap-juce developers (@atsushieno) have to deal with it.
- aap-juce plugins only support MIDI1 events so far (its `AudioProcessor` may extend support to UMPs in the future), so it has to translate UMPs to MIDI1 events.
- JUCE parameters are not mapped to AAP ports anymore. One and only MIDI2 in port handles the parameter changes.
- JUCE plugin clients have to translate MIDI1 inputs to UMPs, then pass to the AAP midi2 port.

