Welcome to the mmlgb wiki!

## Commands ##

| Command | Description |
|:--------|:------------|
| `cdefgab` | Play note. Append `#`/`+` for sharp notes and `-` for flat notes.<br>Specify length by appending number, e.g. `c#4` is a C# quater note.<br>Add `.`/`..` for dotted and double dotted notes. |
| `r` | Rest. Specify length by appending number. |
| `o` | Followed by number specifies to change octave. |
| `>`,`<` | Go one octave up or down. |
| `l` | Followed by number specified default note length. Add `.`/`..` for dotted and double dotted notes. |
| `v` | Followed by number 0-15 sets channel volume. Volume is not changed until note is retriggered. For channel 3 (wave) 0-7 is off and 8-15 is on. |
| `;` | Comment. Remaining part of line is ignored. |
| `t` | Set tempo in BPM. Affects all channels at once. |

## Macros ##

### Wave data ###

Wave channel data is defined using the `@w` macro. It takes an identifier and 32 4-bit samples (values from 0-15). 

A triangle wave can for instance be defined with:

```
@w0 = {7, 8, 9, 10, 11, 12, 13, 14, 15, 15, 14, 13, 12, 11, 10, 9, 8, 7, 6, 5, 4, 3, 2, 1, 0, 1, 2, 3, 4, 5, 6, 7}
```

This data can then be loaded to the channel using `@w0`.

### Channel envelope ###

Volume envelopes for channel 1, 2 and 4 are defined using the `@env` macro. It takes two arguments: A direction (1 for increasing, 0 for decreasing) and a length from 0-7.

For instance a decreasing, short envelope is defined with:
```
@env1 = {0, 3}
```

The envelope is then applied to a channel using `@env1`.