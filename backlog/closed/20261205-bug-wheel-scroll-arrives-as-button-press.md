# Bug: A wheel notch arrives as a button press

## Summary

Under the mouse mode `TerminalDriver::enable_mouse_reporting()` turns on, a
wheel notch is decoded as `MouseInputKind::Drag` in SGR mode and as
`MouseInputKind::LeftPress` in X10 mode, so `ScrollUp` and `ScrollDown` are
unreachable there. The smallest input that shows it is
`ESC [ < 96 ; 10 ; 5 M`, which decodes as `Drag` rather than `ScrollUp`.

Reported as [20261205-feedback-112654](../closed/20261205-feedback-112654.md): an
application bound the wheel to scrolling and got nothing, because there was no
wheel input to bind.

## Reproduction

```rust
let mut buffer = InputBuffer::new();
buffer.feed(b"\x1b[<96;10;5M");   // wheel up, motion bit set
assert_eq!(buffer.next(), Some(Input::Mouse(MouseInput {
    kind: MouseInputKind::ScrollUp,   // fails: Drag
    position: Position { row: 4, col: 9 },
    ctrl: false, alt: false, shift: false,
})));

buffer.feed(b"\x1b[<97;10;5M");   // wheel down, motion bit set
// fails: Drag
```

`96` is `64 | 0x20` and `97` is `65 | 0x20`: the wheel codes with the motion bit
that `?1002` puts on every report. The same bytes reach the decoder from a real
terminal and from `termnix`'s `write_mouse`, so the sequence is what a
`?1002` terminal actually sends.

To see it end to end, call `enable_mouse_reporting()` and scroll: the terminal
writes `ESC [ < 96 ; c ; r M` and `ESC [ < 97 ; c ; r M`.

## Observed behavior

`create_sgr_mouse_input` tests the motion bit before it looks at the button
code, and answers `Drag` for anything with `0x20` set:

```rust
let drag = (button & 0x20) != 0;

let kind = if drag {
    MouseInputKind::Drag
} else if is_release {
    ...
} else {
    match button {
        64 => MouseInputKind::ScrollUp,
        65 => MouseInputKind::ScrollDown,
```

So `96` and `97` never reach the `64` and `65` arms. The arms themselves are
right; only the order of the tests puts them out of reach.

`create_x10_mouse_input` has the same cause on the legacy path. A wheel notch
arrives with `0x20 + 32 + 64 = 0x80` in the button byte, which matches neither
`96` nor `97` and survives `button_byte & !0x1C` as `0x80`, so it falls through
to the two-bit fallback and comes out `LeftPress` (`0x80 & 0x03 == 0`).

`test_parse_mouse_scroll_events` passes because it feeds `ESC [ < 64 ; ...` and
`ESC [ < 65 ; ...`, the codes without the motion bit -- the one bit a
hand-written scroll test tends to leave out.

## Expected behavior

[`MouseInputKind::ScrollUp`](crate::MouseInputKind::ScrollUp) is documented as
"the wheel turned away from the user" and `ScrollDown` as "the wheel turned
toward the user". A wheel notch is a wheel notch whether the terminal was asked
for `?1000`, `?1002`, or `?1003`: the motion bit reports that a pointer is
moving, and it says nothing about whether the thing that moved was the wheel.

`enable_mouse_reporting` asks for `?1002h`, described in the code as "enable
button event tracking and motion", so under the crate's own documented mode a
wheel notch carries the bit. An application that has asked for mouse input
therefore has to receive the wheel, and today it cannot.

## Notes

Which test comes first is the shape of the fix, not what the values mean. With
the motion bit set aside, `64` and `65` already name the wheel correctly, and
`create_x10_mouse_input` already names `96` and `97`; what both functions need
is a wheel test ahead of the motion test rather than a rewritten mapping.

Hoisting the wheel test is not as small as it looks, because `0x40` means
"wheel" in SGR and "drag" in the X10 code that `create_x10_mouse_input` reads
(`64 => MouseInputKind::Drag`). The two paths need the check written for the
encoding each is reading, not one expression shared between them.

`?1003` (any-event tracking) sets the motion bit on ordinary moves too, and is
not enabled by `enable_mouse_reporting`; it is named here only because a caller
that turns it on by writing the sequence itself has to get the same answer for
the wheel.

The tests that would have caught this feed the bytes a `?1002` terminal writes:
`96` and `97` in SGR, `0x80`-style button bytes in X10. `test_parse_mouse_scroll_events`
should keep its `64`/`65` cases, since a terminal that was never asked for
motion still sends those, and gain the motion-bit cases beside them.

## Outcome

Fixed in `181a792`, merged as #50. The wheel is now tested before the motion
bit in both decoders, and each encoding names the wheel with the mask its own
codes need.

The `0x40` difference the Notes called out did not become a shared expression.
SGR keeps `0x20` inside the wheel's code (`96 = 64 | 0x20`) and masks it off
with the modifiers; X10 carries motion as a separate `0x80` on top of
`0x60`/`0x61` and masks that instead. Two masks, one rule.

The first attempt masked SGR with `!0x1C`, on the assumption that `0x20` was a
flag rather than part of the code. It left `96` as `96` and changed nothing.
The arithmetic (`96 & !0x1C == 96`) is what caught it; the failing test said
only `Drag`.

`test_parse_mouse_scroll_events` kept its `64`/`65` cases, since a terminal
never asked for motion still sends those, and gained the motion-bit cases as
`test_parse_mouse_scroll_events_with_motion_bit` and
`test_parse_mouse_x10_x11_mode_scroll_with_motion_bit`. Two further tests pin
what must not change: `35` in SGR and `0x40` in X10 stay `Drag`, so a `?1003`
move and an ordinary drag are not swept up by the wheel test.
