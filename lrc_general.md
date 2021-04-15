This page specifies how WEBSF.Spec treats data structured in LRC, xLRC and TRC formats.

## Structure
### Format Structure
```
<metadata area>
<lyrics>
```
## Parsing
### Escaping
This behaviour does not exist in the original LRC specification.

The parser uses `\` character as the hint of escaping. Unlike normal parsers, this only processes `\n`, `\\` and `\]`.
### Events
A line starts with `[` is treated as an event announcement. It could indicate the declaration of metadata, or a line of lyrics.

If a number is behind `[`, the line is treated as lyrics. If a letter is behind `[`, the line is treated as metadata. Otherwise, it should silently throw an error, and ignore the line.
#### Metadata
#### Lyrics
##### Plain text
##### Timed text
### Comment
This behaviour does not exist in the original LRC specification.

The parser should treat `#` and `//` as the symbols for commenting. A line is treated as a comment if it begins with `#`. All of the characters after the `//` symbols in the same line is treated as a comment.
## Example
### `metadata`
```
[ar:Pinkie Pie] // [artist:Pinkie Pie]
[au:Daniel Ingram] // [author: Lorem Ipsum Dolor]
[al:It's a Pony Kind of Chrismas] // [album: Dolor sit amet]
[ti:Pinkie's Present] // [title: Pinkie's Present]
[gr:ragtime] // []
[yr:2016] // [year:2016]
[length:((00:)01:)46.604]
[total:106604]
[by:Ediel Chedlyramber]
[tr:1] // [track:1]
[offset:+1000]
[re:WEBSF.Spec/dev WebMP/0.30]
[ve:0.30]
[img:data:image/jpeg;base64,P]
```
### `lyrics`
```
[00:00.3] First line
[00:00.76] Line 1
[00:01.200] Line 2
[00:00:03.27] Line 3
[00:00:04.128] Line 4
```