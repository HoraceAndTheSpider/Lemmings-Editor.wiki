# Audio and Music Data

The supplied archive contains a substantial amount of Amiga IFF audio data, but the presence of named samples should not be confused with proof of the music sequencing format.

This page records only the formats that have been directly identified.

## Raw 8SVX resources

There are **52 files** which already begin with:

```text
FORM .... 8SVX
```

They are valid IFF 8SVX sample resources.

Examples include:

- `BasicFX`
- `FullFX`
- `zap`
- `springy`
- `dogbark1`
- `piano`
- `piano1`
- `sax`
- `chello`
- `strings2`
- `elecguitar`
- `elecbass`
- `acoustic`
- `abass`
- `snare`
- `clap`
- `tbassdrum1`
- `tbassdrum2`
- `tshaker`
- `brass1`
- `synthlead`
- `alead`

The filenames strongly suggest a mixture of sound effects, percussion and pitched instrument samples.

## Music-named binary resources

The archive also contains files with tune-like names such as:

- `tim1`
- `tim2`
- `tim3`
- `tim4`
- `tim6`
- `tim8`
- `tenlem`
- `cancan`
- `doggie`
- `mountain`
- `lemming1` and related names.

These must not automatically be described as 8SVX.

For example, `tim1` is ByteKiller-compressed and decompresses to a custom binary data block rather than an IFF `FORM 8SVX` file.

That strongly indicates a distinction between:

```text
sample/instrument resources
and
music sequence / playback data
```

## External tune reference

The Exotica Lemmings page is useful for correlating recognised in-game music names with the supplied resource names:

https://www.exotica.org.uk/wiki/Lemmings

It should be used as identification evidence alongside the actual binary data rather than as a substitute for decoding the sequence format.

## Current known boundary

The following are proven:

- 52 raw IFF 8SVX resources are present;
- tune-named files are not necessarily 8SVX;
- at least some tune-named files are ByteKiller-compressed custom binary data.

The exact music command/sequence format and level-to-tune selection table have not yet been decoded and remain on [[Further Investigation]].
