This page specifies how WEBSF.Spec treats data structured in LRC, xLRC and TRC formats.

## Structure
### Format Structure
```
<metadata area>
<lyrics>
```
### Example
#### `metadata`
```
[ar:Lorem Ipsum]
[au:Lorem Ipsum Dolor]
[al:Dolor sit amet]
[ti:A Chrismas Carol]
[length:(hh:)mm:ss.xx]
[total:114514]
[by:Sit Amet]
[offset:+1000]
[re:WEBSF.Spec/dev WebMP/0.30]
[ve:0.30]
```
#### `lyrics`
```
[00:00.3] First line
[00:00.76] Line 1
[00:01.200] Line 2
[00:00:03.27] Line 3
[00:00:04.128] Line 4
```