# Interim text tail and animated replace: implementation plan

- Written on 2026-12-05 against `origin/master` at commit `f0522e2f`.
- Reference package: `elegant_transcript_renderer_flutter` at commit `8d243390`
  (version 0.0.2), called "the renderer" below.
- This document is a plan. No source code was changed to write it.

Every key claim carries one of three marks:

- **[read]** means I verified it by reading the code named in the sentence.
- **[spike]** means I verified it by running a throwaway test. The spikes lived
  in a scratch package outside both repositories and were deleted. Section 13
  lists what each one showed.
- **[unverified]** means it is a design expectation that nothing has proved yet.

## 1. Summary

Two opt-in features are added for live dictation.

1. **Interim tail.** A `QuillController` can hold interim text that is drawn
   after the last line of the document and is never part of the document.
2. **Animated replace.** A `QuillController` can replace its whole content, and
   the editor animates from the old text to the new text word by word.

The design reuses the renderer's `RenderMagicLabel` as a render object, whole,
instead of copying its motion code. `RenderEditor` gains up to two extra
children that it creates itself and that exist only while a feature is active:

- a **tail label**, which draws the interim text below the last line, and
- an **overlay label**, which draws the moving words during a replace.

Document lines are never laid out differently. At rest every line is the same
`RichText` inside the same `RenderParagraphProxy` as today. During a replace the
editor measures where each word was, lets the document lay out normally with the
new content, measures where each word is now, and has the overlay label animate
between the two while the affected paragraphs skip their own painting.

`RenderEditableTextLine` is not changed at all. The child list of `RenderEditor`
(its lines and blocks) is not changed. `RenderEditor` gets three guarded
branches (child bookkeeping, layout, paint) and `RenderParagraphProxy` gets a
switch that skips painting.

The two decisions that carry the most risk:

1. **Depending on the renderer.** The renderer repository is private and has no
   licence text, and this fork is public and runs `flutter pub get` in CI
   **[read]**. A git dependency keeps the renderer's source private but needs a
   CI credential. Copying the code into the fork would publish it. The plan
   recommends the dependency and asks for a decision in open question 1.
2. **The overlay needs new entry points in `RenderMagicLabel`.** Today the label
   decides by itself where its words go. The overlay needs to be told where the
   words are, and to start from a given state. That is an addition to the
   renderer (prerequisite R3 in section 4) that has been designed by reading the
   label's code but has not been prototyped **[unverified]**. The tail does not
   depend on it and ships first.

## 2. Terms used in this plan

- **Tail**: the interim text drawn after the last line of the document.
- **Tail label**: the `RenderMagicLabel` that draws the tail.
- **Overlay label**: the `RenderMagicLabel` that draws moving words during an
  animated replace. It covers the whole editor and exists only while a replace
  animates.
- **Segment**: a direct child of `RenderEditor`, which is either one line
  (`RenderEditableTextLine`) or one block (`RenderEditableTextBlock`, for
  example a list or a code block). The doc comment of `RenderEditor` already
  uses this word.
- **Still segment**: a segment whose text, styles and size are the same before
  and after a replace. It may only move up or down.
- **Changed segment**: any other segment that is visible before or after a
  replace.
- **Token**: one word or one punctuation mark, as the renderer's `tokenize`
  splits text. A token has a stable id (`MagicToken.id`).
- **Snapshot**: a record, taken from the render tree, of the tokens of the
  visible segments: their text, their styled span and their position in
  `RenderEditor` coordinates.
- **Hand-over**: the frame in which painting of a paragraph switches between
  the paragraph itself and the overlay label. There is one at the start of a
  replace animation and one at its end.
- **Motion host**: the new class `EditorMotion`, owned by `RenderEditor`, that
  creates the two labels and holds everything this plan adds to rendering.

## 3. Public API

### 3.1 `QuillController`

```dart
/// The interim text shown after the last line of [document], or an empty
/// string when there is none.
///
/// Interim text is never part of [document]. It does not appear in
/// `document.toDelta()`, in the plain text, in [changes], in the undo
/// history, in [selection] or on the clipboard.
String get interimText;

/// Shows [text] after the last line of the document, without adding it to
/// the document.
///
/// Use it for speech that is not final yet. Call it again with the words so
/// far each time they change: the new text is matched against the text that
/// is showing, so words that stay keep their place, new words fade in, and a
/// corrected word changes in place. A pulsing ellipsis follows the last word.
///
/// This does not notify the listeners of this controller, change the
/// selection, request focus or touch the keyboard. An empty [text] is the
/// same as [clearInterimText]. A read-only editor shows no interim text.
void setInterimText(String text);

/// Removes the interim text. Its words fade out and the editor shrinks back.
///
/// Like [setInterimText], this changes nothing in the document, the
/// selection, the focus or the keyboard.
void clearInterimText();

/// Replaces the whole content of [document] with [content], on this same
/// [Document] object.
///
/// [content] must be a document delta: only inserts, ending with a newline.
/// Anything else throws an [ArgumentError] and leaves the document as it was.
///
/// When [animate] is true and an editor is showing this controller, the
/// editor animates from the old text to the new text: words that stay slide
/// to their new place, changed characters cross-fade, removed words fade out
/// and new words fade in. When most of the visible text changes, the old text
/// fades out as a whole and the new text fades in word by word. Pass
/// `animate: false` to show the new content at once, for example when
/// loading saved content.
///
/// The selection is moved with the text around it. A caret that sits exactly
/// where new text is inserted stays in front of that text. Pass [selection]
/// to set the selection yourself instead; it is clamped to the new document.
///
/// Unless [keepInterimText] is true the interim text is cleared, and when the
/// replace animates, its words take part in the animation, so words that are
/// now in the document slide into it.
///
/// The change is reported once on [changes] with [ChangeSource.remote]. It
/// adds no undo step, and it clears the undo and redo history, as assigning a
/// new document did. It does not request focus, open or close the keyboard,
/// or scroll to the caret. [onReplaceText] is not called.
void replaceContent(
  Delta content, {
  bool animate = true,
  TextSelection? selection,
  bool keepInterimText = false,
});

/// [replaceContent] with the content of [other].
///
/// [other] is only read. This controller keeps its own [document] object.
void replaceContentWithDocument(
  Document other, {
  bool animate = true,
  TextSelection? selection,
  bool keepInterimText = false,
});
```

### 3.2 `QuillEditorConfig` and `QuillRawEditorConfig`

```dart
/// The style of the interim text set with
/// [QuillController.setInterimText].
///
/// It is merged over the paragraph style of the editor's [DefaultStyles].
/// When null, interim text uses the paragraph style with its colour at 60%
/// opacity.
final TextStyle? interimTextStyle;
```

There are no settings for durations, curves or the rewrite threshold. The labels
use the renderer's defaults (move 360 ms, fade 280 ms, stagger 50 ms,
`Curves.easeOutCubic`, rewrite threshold 0.5, batch 360 ms), which is what
"match the renderer" means **[read: defaults of `MagicLabel`]**.

### 3.3 Internal surface (not exported, marked `@internal`)

- `QuillController.interimTokens`, a `ValueNotifier<List<MagicToken>>`. The
  editor listens to it. `setInterimText` updates it with
  `reconcileTokens(previous, tokenize(text), newId)`.
- `QuillController.contentReplacement`, a `ValueNotifier` that receives a new
  record for each `replaceContent` call. The record holds `animate`,
  `keepInterimText` and the caret offset before the replace.

Both are separate from `notifyListeners()` on purpose. The editor's listener for
the controller, `QuillRawEditorState._didChangeTextEditingValue`, calls
`requestKeyboard()` when the keyboard is not showing, and otherwise schedules
`_showCaretOnScreen()` **[read]**. A tail update that went through
`notifyListeners()` would therefore open the keyboard or scroll to the caret.

## 4. Using the renderer: what is depended on, and what it needs first

### 4.1 Choice per piece

| Piece of the renderer | Choice | Reason |
| --- | --- | --- |
| `tokenize`, `RawToken`, `MagicToken`, `reconcileTokens` | Depend, as exported today | Pure functions. Token identity has to follow the same rules as the renderer, and using the same function guarantees it. |
| `RenderMagicLabel`, and behind it `Glyph`, `GlyphPainter`, `Clock`, `placeGlyphs`, `RebuildEstimator` and the bidi code | Depend, used whole as a render object | The label holds all the motion rules: stagger, take turns, character swaps, jumps, rewrite, height, batching and the ellipsis. They live in private methods of `render_magic_label.dart`, a file of about 1,500 lines **[read]**. Hosting the label gives the fork that behaviour without a copy. The classes behind it stay private to the renderer. |
| `ellipsisId` | Depend, needs an export (R0) | The label pulses the last token only when its id is identical to `ellipsisId`, which the package does not export **[read]**. |
| `matchLcs` | Depend, needs an export (R0) | Used to match segments before and after a replace. |
| `MagicLabel` (the widget), `TranscriptController`, the list, the scrollbar | Not used | The editor creates the render object itself. |
| Anything ported | None | See the next paragraph. |

Nothing is copied into the fork. A copy would be about 3,700 lines of the
renderer's label and matching code plus its tests, it would drift from a package that is
still changing fast, and it would put private, unlicensed source into a public
repository.

The two packages resolve together: both ask for Dart `^3.13.0` and Flutter
`>=3.47.9` **[read]**, and a scratch package that depended on both by path
resolved and ran tests **[spike S7]**. The renderer brings one transitive git
dependency, `super_sliver_list_fork`, which is public **[read]**.

Suggested entry in the fork's `pubspec.yaml`, pinned to a commit so that renderer
changes arrive only when the pin is moved:

```yaml
  elegant_transcript_renderer_flutter:
    git:
      url: https://github.com/T-Pro/elegant_transcript_renderer_flutter.git
      ref: <commit that contains the prerequisites>
```

If the consuming app also depends on the renderer, both must resolve to the same
commit. The app should pin it with `dependency_overrides`, as the fork already
does for `quill_native_bridge` **[read]**.

**Fallback if open question 1 rules the dependency out.** Copy
`lib/src/label/*.dart` (except `magic_label.dart`) and
`lib/src/algorithms/*.dart` into `lib/src/editor/motion/label/`, and apply R2
and R3 to the copy. The rest of this plan stays the same, because the fork only
talks to the label through the entry points listed here. Do not do this without
an explicit decision: it publishes the renderer's source.

### 4.2 Prerequisites in the renderer

All are additions with defaults that leave current behaviour unchanged. The
renderer's existing tests, including the pinned work counts in
`test/label/work_count_test.dart`, must pass unchanged after each.

**R0: exports.** Needed by the tail. Export `ellipsisId` and `matchLcs` from
`lib/elegant_transcript_renderer_flutter.dart`.

**R2: styled tokens.** Needed by the overlay. Today `RenderMagicLabel._shape`
builds every painter from the label's single `style` **[read]**. Add an optional
`spanBuilder` on `RenderMagicLabel`:

```dart
/// Builds the styled text of [token]. Its plain text must equal `token.text`.
/// When null, tokens use the label's style, as today.
typedef TokenSpanBuilder = InlineSpan Function(MagicToken token);
```

Behaviour: painters are shaped from the built span. When a token that stays has
the same text but a different span from the one it was shaped with, the whole
token cross-fades (the path `_updateKept` and `_swap` take today when the text
changes, with nothing kept at either end). The box used for overlap tests
(`_boundsAt`) uses the painter's own height instead of the label's line height,
so a header word and a body word are both covered.

**R3: caller placement and transitions.** Needed by the overlay. Suggested
shape; the renderer change may refine it as long as the capabilities stay:

```dart
/// Lets the owner of a label decide where its tokens go.
abstract class MagicLabelLayoutDelegate {
  /// Called at the start of each layout. Returns an update to start in this
  /// layout, or null when there is none.
  MagicLabelTransition? takeTransition();

  /// Where each of [tokens] goes for [maxWidth], and the size of the content.
  ///
  /// [frameShifts], when given, says how far the block that holds each token
  /// moved as a whole. A token is judged to slide or to jump by its movement
  /// minus that shift.
  ({List<Offset> offsets, Size size, List<Offset>? frameShifts}) place(
    List<MagicToken> tokens,
    double maxWidth,
  );
}

/// Shows [from] at [fromOffsets] with content size [fromSize] at once, then
/// animates to [to], placed by the delegate.
class MagicLabelTransition { /* from, fromOffsets, fromSize, to */ }
```

Also on `RenderMagicLabel`: `layoutDelegate`, a public `offsetOf(Object id)`
(today `debugTargetOffsetOf`), `isAnimating` (today `debugIsAnimating`),
`finishAnimations()` (today the private `_finishAnimations`), `moveProgress`
(the eased 0 to 1 progress of the current update's slides and height change) and
an `onFrame` callback that fires on each tick while the label animates.

How the label implements a transition, all with methods it already has
**[read]**: finish what is running; sync the `from` tokens without animation and
give them their offsets directly; sync the `to` tokens with animation
(`_syncGlyphs`), which schedules departures, swaps and arrivals; then place
through the delegate and call `_adopt` with animation, which routes slides and
jumps and times the stages; and animate the height from `fromSize` to the new
size. The delegate is asked from inside the label's own `performLayout`, so the
owner never changes the label during layout.

The label keeps deciding "rewrite" by itself with `_isRebuild`. Its estimate
treats the tokens as one wrapped paragraph, which is rougher for a document than
for a transcript line; see risk 8.

**R4: one layer for a group fade (optional, performance).** `GlyphPainter`
paints every token that is not fully opaque inside its own `saveLayer`
**[read]**. When many tokens fade with the same opacity, as in a rewrite, paint
them in one layer. Decide after the device measurements in phase 8.

## 5. Rendering design

### 5.1 The render tree

At rest, with no interim text and no replace running, the tree is exactly
today's:

```
RenderEditor                               (children: segments only)
├─ RenderEditableTextLine                  (repaint boundary)
│  ├─ leading (optional)
│  └─ RenderParagraphProxy ─ RenderParagraph      <- the line's RichText
├─ RenderEditableTextBlock
│  ├─ RenderEditableTextLine ─ … ─ RenderParagraph
│  └─ RenderEditableTextLine ─ … ─ RenderParagraph
└─ RenderEditableTextLine ─ … ─ RenderParagraph
```

While interim text shows and a replace animates:

```
RenderEditor
├─ RenderEditableTextLine                  still segment: painted as today,
│  └─ RenderParagraphProxy ─ RenderParagraph      shifted up or down in paint
├─ RenderEditableTextBlock                 changed segment
│  ├─ RenderEditableTextLine               caret, selection, bullet: painted
│  │  └─ RenderParagraphProxy (hideText)   as today; the text is not painted
│  └─ RenderEditableTextLine
│     └─ RenderParagraphProxy (hideText)
├─ RenderEditableTextLine ─ …
│
├─ RenderRepaintBoundary ─ RenderMagicLabel   tail label, below the last line
└─ RenderRepaintBoundary ─ RenderMagicLabel   overlay label, covers the editor,
                                              paints the words of changed
                                              segments at animated positions
```

The last two are not in the editor's child list. `RenderEditor` creates them,
adopts them with `adoptChild`, and drops them when they have nothing left to
show. Flutter's own `RenderEditable` holds its painter children the same way,
and `RenderEditableTextLine` in this fork holds `_leading` and `_body` the same
way **[read]**. A label created and adopted by another render box, with no
widget, laid out, streamed words, grew, shrank and stopped its ticker correctly
**[spike S9]**.

### 5.2 Existing classes that change

**`QuillController`** (`lib/src/controller/quill_controller.dart`). The API of
section 3. `dispose` disposes the two notifiers.

**`QuillEditorConfig`, `QuillRawEditorConfig`, `QuillEditorState.build`**. The
new `interimTextStyle` field, and passing it from one config to the other where
`QuillEditorState.build` constructs `QuillRawEditorConfig`.

**`QuillRawEditorState`** (`raw_editor_state.dart`).

- In `initState`, `didUpdateWidget` and `dispose`, next to the existing
  `controller.addListener(_didChangeTextEditingValueListener)`, it also listens
  to `interimTokens` and `contentReplacement`.
- The interim listener sets the tokens on `renderEditor` directly. It does not
  call `setState`, so the document widgets are not rebuilt for a tail update and
  the editor's `_dirty` flag is not touched.
- The replacement listener asks the motion host to take its snapshot (only when
  the replace animates), then calls `_markNeedsBuild()` and schedules
  `_updateOrDisposeSelectionOverlayIfNeeded()` after the frame.
- Both branches of `build` pass the motion inputs to
  `QuillRawEditorMultiChildRenderObject`: the interim tokens (an empty list when
  `widget.config.readOnly` is true), the resolved tail style, the text scaler,
  the locale, whether animations are disabled
  (`MediaQuery.disableAnimationsOf`), and `this` as the `TickerProvider`. The
  state already mixes in `TickerProviderStateMixin` **[read]**.

**`QuillRawEditorMultiChildRenderObject`** (`raw_editor_render_object.dart`).
New fields for those inputs, set on `RenderEditor` in `createRenderObject` and
`updateRenderObject`.

**`RenderEditor`** (`lib/src/editor/editor.dart`). It holds an `EditorMotion?`
that is null until the first interim text or the first animated replace.

- *Child bookkeeping.* New overrides of `attach`, `detach`, `redepthChildren`,
  `visitChildren` and `debugDescribeChildren` call `super` and then include the
  label children when they exist. `RenderEditor` overrides none of these today
  **[read]**. `visitChildrenForSemantics` leaves the overlay label out.
- *`performLayout`.* After the existing loop over the segments: if a tail label
  exists, lay it out at the content width and add its height to the extent; if
  an overlay label exists, lay it out and take the editor's height from it. With
  no labels the method does what it does today.
- *`paint`.* After `defaultPaint`, paint the labels. While a replace animates,
  the call to `defaultPaint` is replaced by the same loop with a vertical paint
  shift per still segment.
- *Intrinsic heights.* `RenderEditor` adds the tail label's intrinsic height to
  what `RenderEditableContainerBox` computes.

`hitTestChildren` is unchanged. It only visits the segments, so the labels never
take a pointer event.

**`RenderParagraphProxy`** (`lib/src/editor/widgets/proxy.dart`). One property:

```dart
/// While true, the paragraph is laid out and answers every text query as
/// usual, but is not painted. The motion host sets it while the overlay
/// label paints this line's words.
bool hideText = false; // the setter calls markNeedsPaint
```

and a `paint` override that skips `super.paint` while it is true. Layout, caret
and selection queries, hit testing and semantics do not go through `paint`
**[read]**.

### 5.3 New classes

**`EditorMotion`** (`lib/src/editor/motion/editor_motion.dart`). The motion
host. It creates, adopts and drops the two labels through callbacks into
`RenderEditor`; holds the snapshot taken before a replace; implements
`MagicLabelLayoutDelegate` for the overlay label; sets and clears `hideText`;
and computes the paint shift of still segments. It is the only file besides
`quill_controller.dart` that imports the renderer.

**`line_snapshot.dart`** (`lib/src/editor/motion/line_snapshot.dart`). Pure
functions used by the motion host:

- `sliceSpan(InlineSpan root, int start, int end)` returns the text between two
  offsets as a `TextSpan` in which each piece carries its fully merged style.
- A function that, for one `RenderParagraph`, returns its tokens with their
  character ranges, their sliced spans and their positions.
- A function that returns the part of `RenderEditor` that is inside the nearest
  viewport.

### 5.4 What stays untouched

`RenderEditableTextLine`, `EditableTextLine`, `TextLine` and its state,
`RichTextProxy`, `RenderEmbedProxy`, `RenderEditableTextBlock`,
`EditableTextBlock`, `RenderEditableContainerBox` (including `childAtPosition`
and `childAtOffset`), `CursorCont` and `CursorPainter`, the selection overlay,
the gesture detector builder, `RawEditorStateTextInputClientMixin`, `Document`,
`History` and the rules. The existing `document` setter and `compose` on
`QuillController` keep their behaviour.

### 5.5 How the tail works

1. `setInterimText('the patient reports')` reconciles the text into tokens and
   sets `interimTokens`. Nothing else on the controller changes.
2. `QuillRawEditorState` hands the tokens, plus the ellipsis token, to
   `RenderEditor`, which creates the tail label on first use.
3. `RenderEditor.performLayout` lays the tail label out at the width of the
   content (inside the editor's padding and `maxContentWidth`) and places it
   directly after the last segment, above the bottom padding. If the last
   segment is an empty paragraph, the tail starts on that empty line instead of
   below it, so an empty document shows the interim text where the first line
   is.
4. The label does the rest by itself: words fade in, staggered; a later
   `setInterimText` with more or corrected words reconciles by token id; the
   ellipsis pulses; the label's height follows its text with the same motion,
   and because `RenderEditor` uses that height in its own layout, the editor
   grows smoothly **[spike S9]**.
5. `clearInterimText()` sets an empty token list. The words fade out, the height
   returns, and when the label reports that it no longer animates, `RenderEditor`
   drops it.

The tail label sits in its own `RenderRepaintBoundary`. A repaint boundary that
needs paint is repainted by the pipeline without marking its parent
**[read: `RenderObject.markNeedsPaint`]**, so the frames of the ellipsis pulse
repaint only the tail, not the editor and not the app's scroll view.

### 5.6 How an animated replace works

The method is: measure the old state, let the document lay out the new state
normally, measure the new state, and animate between the two.

**Step 1, in the `replaceContent` call.** The controller computes
`diff = document.toDelta().diff(content)`, composes it into the document with
the history switched off, clears the history, maps the selection through the
diff, notifies its listeners with `ignoreFocusOnTextChange` set, and then sets
`contentReplacement`.

**Step 2, still in the same call.** The editor's replacement listener runs. At
this moment the document is already new but the render tree still holds the
layout of the last frame **[spike S8]**. The motion host takes the "before"
snapshot from it: for each segment inside the visible part of the editor, its
top, its height, and for each of its paragraphs the tokens, their spans and
their positions. It also takes the tokens of the tail label and their positions,
unless `keepInterimText` is true, and empties the tail label without animation.
Then the editor schedules a rebuild. If a replace animation is already running,
it is finished first.

**Step 3, in the next frame's layout.** `RenderEditor.performLayout` lays out
the segments with the new content. Nothing here is new code. Then it lays out
the overlay label, which asks the motion host for a transition. The motion host:

1. takes the "after" snapshot of the segments that are now visible;
2. matches old segments to new segments with `matchLcs` on their text, and marks
   a matched pair as *still* when the spans and the size are equal;
3. builds one flat token list from the old changed segments, in reading order,
   and one from the new changed segments, and gives the new tokens their ids
   with `reconcileTokens`, so a word that survives keeps its id wherever it now
   is;
4. checks the limits of section 6.9, and gives up (shows the new content at
   once) when they are exceeded;
5. sets `hideText` on the paragraphs of the new changed segments and returns the
   transition: old tokens at their old positions, the old content height, and
   the new tokens.

The label then asks where the new tokens go, and the motion host answers from
the paragraphs that have just been laid out. The label animates from one to the
other. The first painted frame of the transition shows the old words at their
old positions, drawn by the overlay label, so nothing jumps at the hand-over.

**Step 4, each frame.** The overlay label ticks and repaints itself. While its
height animates it asks for layout, and `RenderEditor` takes its own height from
it. `RenderEditor` repaints while still segments are shifting.

**Step 5, the end.** When the overlay label reports that it no longer animates,
the motion host clears every `hideText`, and `RenderEditor` drops the overlay
label. The paragraphs paint themselves again at exactly the positions the
overlay words ended on.

At every layout during the animation the motion host checks that the transition
still describes the tree: the same paragraphs, with the same spans. If not (the
user typed, the theme changed, a line was added), it ends the transition at
once. This single check is what makes editing during a replace safe.

## 6. Answers to the questions

### 6.1 Styled text

Your expectation is right in substance, with one correction about where the
style is read from.

Each token's style is taken from the `InlineSpan` that `text_line.dart` has
already built for the line, read from `RenderParagraph.text`, and not computed
again from the leaf. The per-leaf style code is private to `_TextLineState`
(`_getInlineTextStyle`, `_getTextSpanFromNode`) and the span can also come from
the app's `textSpanBuilder` and `customStyleBuilder` **[read]**. Reading the
finished span needs no access to that code and automatically matches whatever
was painted. `sliceSpan` walks the span tree, merges styles from parent to
child, and returns the pieces that fall inside the token's range. A token that
crosses two leaves, such as a word that is half bold, gets two styled pieces.

`MagicToken` itself gets no style field. The label asks for the span when it
shapes a token (R2).

A token shaped alone from its sliced span has the same glyph positions as inside
the paragraph. Across 84 tokens of a document with a header, bold, a link, list
items, a centred and a justified paragraph, in Roboto, the largest difference in
token width was 0.11 px and the largest shift of a character inside its token
was under 0.001 px **[spike S1]**. A wrapped line with bold and two font sizes,
painted token by token at the positions the paragraph reported, had no pixel
that differed from the same line painted whole **[spike S1b]**.

Limits, each handled by not animating that line (it shows its final state at
once and is never hidden):

- A line that contains a `WidgetSpan`: an inline embed, or the per-character
  spans that `_scriptSpan` builds for superscript and subscript **[read]**.
- A line whose body is a `RenderEmbedProxy` (a block embed).
- A token that the paragraph breaks across two visual lines, such as a very
  long URL.
- A line with right-to-left text **[unverified: bidi was not tested]**.

A decoration that runs across a space, such as the underline of a two-word link
or a background colour, is not painted in the gap between tokens while the line
animates. It reappears at the end. See risk 4.

### 6.2 Where the motion is painted

In the overlay label, in `RenderEditor` coordinates, and not inside each line.

A word can move from one line to another, from a paragraph into a list item, or
from the tail into the document. Each `RenderEditableTextLine` is its own
repaint boundary and its own coordinate system **[read]**, so painting moving
words per line would need every line to paint outside itself and to agree with
its neighbours on timing. One label above the lines has one clock and one
coordinate system.

The motion is confined to the animation as you asked. A paragraph is hidden only
between the two hand-overs, through `RenderParagraphProxy.hideText`. Selection
highlight, caret, hit testing, IME and semantics never go through the overlay:
the line is laid out with its final content from the first frame, and everything
except the painting of its glyphs runs as today.

### 6.3 Where the tail lives

As an extra child of `RenderEditor`, outside the editable child list, as
described in 5.1 and 5.5. It is laid out by `RenderEditor.performLayout` inside
the editor's padding, so it is part of the editor's box. It therefore scrolls
with the content in both modes: with `scrollable: true` it is inside the
editor's own `SingleChildScrollView`, and with `scrollable: false`, which is the
consuming app's case, it moves with the editor in the app's scroll view.

A tap on the tail puts the caret at the end of the document.
`RenderEditableContainerBox.childAtOffset` already returns the last child for a
point below the last segment **[read]**. The editor does not scroll to the tail
by itself; that is left to the app.

### 6.4 Keeping interim text out of the document

Interim text is stored only in `QuillController.interimTokens` and in the tail
label. It never enters the `Document`. Each exit you listed reads only the
document **[read]**:

- `document.toDelta()` and `toPlainText()` read the document's delta and nodes.
- `document.changes` emits only from `Document.compose`.
- The undo history records only from `Document.compose`.
- The selection is a pair of document offsets, clamped to the document length by
  `QuillController._updateSelection`.
- The clipboard is filled by `QuillController.clipboardSelection` from
  `document.getPlainText` and `document.toDelta()`.
- The IME receives `plainTextEditingValue`, built from the document, through
  `updateRemoteValueIfNeeded`.

Phase 1 has one test per exit.

### 6.5 Editing during either feature

**During the tail.** Nothing in the editing path knows about the tail. Typing,
selecting and scrolling work as today. When the document gets taller or shorter,
the tail moves with the last line at once, like any content below an edit. A
tail update does not go through `notifyListeners()`, so it cannot request the
keyboard, restart the cursor timer or scroll to the caret (see 3.3).

**During a replace.** The document is already the new document when the
animation starts. Only the painting is behind. So:

- An edit made while the replace animates applies to the new document in the
  normal way. The next layout sees that a paragraph's span changed, and the
  motion host ends the animation in that frame: remaining words jump to their
  final places, the height takes its final value, and the edit shows as usual.
  The same happens for undo, formatting, a change of width and a theme change.
- A second `replaceContent` during the animation ends the first, then animates
  from the first one's final state.
- The caret and the selection highlight are painted by the lines at their final
  positions from the first frame. Taps are also resolved against the final
  layout while words are still moving, for at most about 0.7 seconds.
- Scrolling is unaffected. The overlay is a child of the editor and scrolls with
  it.

**How the selection maps.** Base and extent are each passed through
`diff.transformPosition(offset, force: false)`, the same call
`QuillController.compose` uses today **[read]**, and then clamped. Text inserted
before the caret pushes it forward, text deleted before it pulls it back
**[spike S8: a caret at 5 moved to 10 when five characters were inserted before
it]**. A caret that sits exactly where text is inserted stays in front of the
inserted text; that is what `force: false` means **[read]**. When the server
writes the dictated words at the caret, the app will usually want the caret
after them, and passes `selection` for that.

**Focus and keyboard.** `replaceContent` notifies listeners with
`ignoreFocusOnTextChange` set. On that path `_didChangeTextEditingValue` only
calls `updateRemoteValueIfNeeded()`, which sends the new text and selection to
the IME if a connection is already open, and returns before `requestKeyboard()`
and `_showCaretOnScreen()` **[read]**. That path does not rebuild the editor
either, which is why the replacement listener calls `_markNeedsBuild()` itself.

**Undo.** The diff is composed with `History.ignoreChange` set, so no step is
recorded, and then the history is cleared. See open question 3.

### 6.6 Height

- *Tail.* The tail label animates its own height when its tokens change, and
  `RenderEditor` adds that height to its extent, so the editor grows and shrinks
  smoothly **[spike S9: 132 px, 213 px, 244 px over successive frames]**.
- *Replace.* The overlay label is given the old content height in the transition
  and reports the new content height from its delegate. It animates between them
  with the same curve and timing as the slides, and `RenderEditor` takes its
  height from the label for as long as the label exists.
- *Still segments* are laid out at their final position at once. While the
  replace animates, `RenderEditor.paint` draws each of them shifted by
  `(old top − new top) × (1 − moveProgress)`, so the lines below a change slide
  to their place together with the height. Hit testing uses the final positions.
- With `animate: false`, with reduced motion, or when the animation is skipped,
  the height changes in one frame, as today.

When the content grows, new words at the bottom can be drawn below the editor's
box for a few frames while the box catches up. The renderer's label behaves the
same way **[read]**.

### 6.7 Off-screen lines and read-only editors

The snapshot covers only the segments that intersect the visible part of the
editor. The visible part is the nearest viewport's rectangle mapped into the
editor with `getTransformTo`; in a scroll view scrolled by 150 px with 120 px of
content above the editor, it came out as the expected rectangle starting 30 px
down **[spike S3]**. Segments outside it are never hidden and never in the
overlay: they show their final state at once. If nothing visible changed, there
is no animation at all.

If the whole editor is outside a lazy viewport, the labels are not painted, and
`RenderMagicLabel` already ends its animations and stops its ticker in that case
**[read: `_expectPaint`]**.

A read-only editor shows no tail: `QuillRawEditorState` passes an empty token
list when `widget.config.readOnly` is true. An animated replace still works in a
read-only editor, since it is only display.

### 6.8 Diffing across block structure

Tokens are matched across the whole visible change, not line by line.

1. *Segments first.* Old and new visible segments are matched with `matchLcs` on
   their text. A matched pair with equal spans and equal size is still: it is
   not tokenized, not hidden, and only slides (6.6). Every other segment is
   changed. A block with one changed line is changed as a whole, so that the
   paint shift stays a concern of `RenderEditor` alone and
   `RenderEditableTextBlock` is not touched.
2. *Then tokens, flat.* The tokens of all old changed segments form one list in
   reading order, and likewise for the new ones. `reconcileTokens` gives ids
   across the two lists. A word that moves from a paragraph to a list item, or
   from one paragraph to the next when two are merged or one is split, keeps its
   id, so it is the same glyph before and after.
3. *No paragraph markers in the list.* A marker token between paragraphs was
   tried and rejected: the longest common subsequence can then match the marker
   in place of a word, and a word that moved across the break lost its identity.
   Without markers, all of the surviving words kept their ids in the same test
   **[spike S6]**.
4. *What the label does with them.* A kept word slides to its new place when the
   move is short, and fades out and in when it would cross other words; that is
   the label's existing rule (`RebuildEstimator.jumps`) **[read]**. With
   `frameShifts` (R3), the move is judged without the part that the whole
   segment moved, so a paragraph pushed down three lines by an insertion above
   it still slides instead of cross-fading. A kept word whose style changed, for
   example on becoming part of a heading, cross-fades as a whole while it moves
   (R2).
5. *Lines added or removed.* The words of a removed segment fade out first, from
   the end. Then everything slides and the height changes. Then the words of an
   added segment fade in, staggered. This is the label's "leave, move, arrive"
   order **[read: `_scheduleDepartures`, `_timeSlides`, `_timeArrivals`]**.
6. *The tail.* The tail's tokens are added to the old list, placed in the list
   at the old caret when the selection is collapsed, and at the end otherwise.
   Dictated text normally lands at the caret, and the subsequence match keeps
   order, so this placement is what lets tail words match the words that the new
   document has at the caret **[unverified]**.

Known limit: the parts of a line that are not text (the bullet or number of a
list item, a checkbox, the bar of a quote, the background of a code block, the
caret and the selection highlight) are painted by the line or block at their
final place from the first frame. They do not slide and do not fade, except that
everything inside a still segment slides with it.

### 6.9 Cost

Per frame:

- *Tail.* Only the tail label repaints. Its work is one `TextPainter.paint` per
  settled word, one small `saveLayer` per word that is fading, and three for the
  ellipsis **[read: `GlyphPainter`]**. An utterance is tens of words. It does
  not depend on the length of the document.
- *Replace.* The overlay label repaints: one paint per token of the changed
  visible segments, with a `saveLayer` for each token that is fading at that
  moment. While still segments shift or the height changes, `RenderEditor` also
  repaints and lays out. Both are loops over its direct children in which each
  child is clean: a layout call that returns at once, and a paint call that
  reuses the child's layer for lines. That is less work than the editor does
  today for one typed character, which rebuilds the widgets of every segment
  **[read: `_buildChildren`]**. The app's scroll view lays out again each frame
  while the height animates, which is inherent to a smooth height.

Once per replace:

- `Delta.diff` over the plain text of both documents. It uses
  `diff_match_patch`, whose default time limit is one second, after which it
  returns a coarser but valid diff **[read]**.
- One text query per token of the visible segments, to read positions.
- Shaping: one `TextPainter` per token of the changed segments. A word that
  stays with the same style is shaped once and reused.

Where the work is capped:

1. Only visible segments are measured. A long document costs what one screen
   costs, apart from the diff.
2. Still segments are never tokenized or shaped.
3. `maxAnimatedTokens`, a constant in `EditorMotion` with a starting value of
   400. If the old and new changed segments together hold more tokens, the
   replace is shown at once. The value is a guess to be set from the device
   measurements in phase 8 **[unverified]**.
4. `maxDiffLength`, a constant in the controller with a starting value of
   100,000 characters for the two documents together. Above it, the controller
   composes "delete everything, insert the new content" without calling `diff`,
   clamps the selection, and does not animate **[unverified]**.
5. With reduced motion (`MediaQuery.disableAnimationsOf`), nothing animates and
   the ellipsis does not pulse.

Not measured on a device: frame times with several hundred fading tokens. That
is the reason for R4 and for the cap.

## 7. Alternatives considered

1. **Paint moving words inside each line.** Rejected. Words that change line
   would have to cross between repaint boundaries, every line would need its own
   clock, and `RenderEditableTextLine.paint` and its layout would both change.
2. **A painter object called from `RenderEditor.paint`, with no extra child.**
   Rejected for two reasons. `RenderEditor` is not a repaint boundary, so every
   frame of the ellipsis pulse would repaint up to the nearest boundary above
   the editor, which in the app can be the whole scroll content. And the motion
   code would have to be taken out of `RenderMagicLabel` into a separate engine
   first, a large change to the renderer's most delicate file, where hosting the
   label needs only additions.
3. **The tail as a widget next to the editor** (a `Column` in
   `QuillRawEditorState.build`). Rejected. The editor's bottom padding would sit
   between the last line and the tail, `maxContentWidth` centring would have to
   be repeated, `expands` and `minHeight` would apply to the wrong box, the
   widget tree around the editor would change, and tail words would not share a
   coordinate system with the overlay.
4. **The tail as a fake line in the editor's child list.** Rejected. Caret,
   selection and hit-test code walk that list and assume one child per document
   node (`childAtPosition`, `getEndpointsForSelection`). A child without a node
   would break them, and a child with a node would put the text in the document.
5. **Interim text inside the document, marked with an attribute**, the way the
   placeholder is. Rejected. It would be in the delta, the plain text, the
   change stream, the history, the selection range and the clipboard, and every
   one of those would need a filter.
6. **Lay the document's words out with the renderer's own word wrap.**
   Rejected. Its positions would not equal the paragraph's (kerning,
   justification, alignment, mixed sizes), so the text would shift at both
   hand-overs. Measuring the real paragraph gives exact end points.
7. **One label per changed line.** Rejected. A word could not keep its identity
   across lines or flow in from the tail.
8. **Replace by swapping the `Document` object**, as the `document` setter does.
   Rejected. The setter resets the selection to zero, listeners of the old
   document's `changes` stream stop receiving events, and there is no diff to
   map the selection with **[read]**. Composing a diff keeps the object, maps
   the selection and reports one change. A diff of six document pairs, composed
   into the old document, produced exactly the new one each time: text edits, a
   header change, list to paragraph, merged paragraphs, a full rewrite, empty to
   full and back, and an embed swap **[spike S5]**.
9. **Copy the renderer's code into the fork.** Kept only as the fallback in 4.1.
10. **A cross-fade of the whole editor.** Rejected as the main design because it
    has no word motion. Listed in open question 6 as a possible fallback above
    the token cap.

## 8. Phases

Each phase is one reviewable change. Phases 0 to 3 deliver the tail. Phase 4
gives the app the replace call without motion. Phases 5 to 8 add the motion.
Test files are new unless noted. Tests that show an ellipsis must advance time
with `pump(duration)`: the label keeps animating while the dots show, so
`pumpAndSettle` does not return **[read: doc comment of `MagicLabel.ellipsis`]**.

### Phase 0: dependency and exports

- **Renderer:** `lib/elegant_transcript_renderer_flutter.dart` (R0),
  `CHANGELOG.md`.
- **Fork:** `pubspec.yaml`, `pubspec.lock`, and the CI workflows if they need a
  credential (open question 1).
- **Done when:** `flutter pub get` and `flutter analyze` pass for the fork and
  for `example/`, locally and in CI.
- **Tests:** in the renderer, a test that imports only the public library,
  builds a token list ending in the ellipsis token, and sees the label keep
  animating.

### Phase 1: interim text on the controller

- **Files:** `lib/src/controller/quill_controller.dart`;
  `test/controller/interim_text_test.dart`.
- **Done when:** the API of 3.1 for interim text exists and nothing renders yet.
- **Tests:**
  - `setInterimText`, `interimText` and `clearInterimText` round trip; an empty
    string clears.
  - After `setInterimText`: `document.toDelta()`, `document.toPlainText()`,
    `plainTextEditingValue`, `selection` and `hasUndo` are unchanged;
    `changes` emits nothing; a listener added with `addListener` is not called.
  - Copying the whole document with `clipboardSelection(true)` leaves
    `pastePlainText` and `pasteDelta` without the interim text.
  - Tokens: a longer text keeps the ids of the words that were there; a
    corrected word keeps its id.
  - `dispose` releases the notifiers (same style as
    `test/editor/editor_leak_test.dart`).

### Phase 2: the tail in the editor

- **Files:** `lib/src/editor/motion/editor_motion.dart` (new),
  `lib/src/editor/editor.dart` (`RenderEditor`, and `QuillEditorState.build`
  for the config), `lib/src/editor/raw_editor/raw_editor_render_object.dart`,
  `lib/src/editor/raw_editor/raw_editor_state.dart`,
  `lib/src/editor/raw_editor/config/raw_editor_config.dart`,
  `lib/src/editor/config/editor_config.dart`;
  `test/editor/interim_tail_test.dart`.
- **Done when:** interim text shows, updates, clears and scrolls as described in
  5.5, and an editor that never receives interim text has the same render tree
  and size as before.
- **Widget tests:**
  - *Inert.* Without interim text, `RenderEditor.visitChildren` yields only the
    segments, and the editor's size equals that of an editor built from the same
    document on `origin/master` behaviour (compare two editors, one with a
    controller that once had and cleared a tail).
  - *Arrive.* After `setInterimText`, sampled over three frames: the first
    word's opacity is between 0 and 1, later words start later, and the editor's
    height increases frame by frame to its final value.
  - *Update.* A second call with more words leaves the first words at opacity 1
    in the same place; a corrected word changes in place.
  - *Clear.* The words fade, the height returns to the original value, the label
    child is gone afterwards, and no frame is scheduled.
  - *Placement.* The tail is below the last line, inside the padding, and
    centred with `maxContentWidth`; with an empty last paragraph it starts on
    that line; with right-to-left direction it starts at the right.
  - *Editing.* With focus and a caret in the middle: after `setInterimText` the
    selection, the focus and the scroll offset are unchanged, and the test text
    input log has no new show or set-editing-state call. Typing a line break
    while the tail shows moves the tail down and keeps its text.
  - *Tap.* A tap on the tail puts the caret at the end of the document.
  - *Read-only.* A read-only editor shows no tail; switching `readOnly` on
    removes a showing tail.
  - *Several editors.* Two editors in one `SingleChildScrollView`, tail on the
    second: only the second grows, and the tail keeps its place relative to its
    editor when the view scrolls.
  - *Reduced motion.* With `disableAnimations`, the tail shows complete in one
    frame and `pumpAndSettle` returns.
  - *Lifecycle.* Swapping the controller on the widget moves the tail to the new
    controller's text; disposing the editor during a fade leaks nothing.

### Phase 3: demo page, streaming part

- **Files:** `example/lib/dictation_demo_page.dart` (new),
  `example/lib/main.dart` (an entry to open it).
- **Done when:** the page of section 9 streams non-final utterances into the
  tail and inserts finals at the caret, on a phone and on a tablet.
- **Tests:** one widget test that pumps the page and runs one simulated
  utterance with the test clock.

### Phase 4: `replaceContent` without motion

- **Files:** `lib/src/controller/quill_controller.dart`,
  `lib/src/editor/raw_editor/raw_editor_state.dart` (the replacement listener:
  rebuild and selection overlay refresh);
  `test/controller/replace_content_test.dart`,
  `test/editor/replace_content_test.dart`.
- **Done when:** the app can stop assigning `controller.document`. The `animate`
  argument is accepted and has no visible effect yet.
- **Tests, controller:**
  - The document equals the new content for: edits inside a paragraph, a header
    added and removed, paragraph to list and back, link added, two paragraphs
    merged, one split, everything rewritten, empty to full, full to empty, and
    an embed replaced.
  - The `Document` object is the same; `changes` emits exactly one event with
    `ChangeSource.remote`; `hasUndo` and `hasRedo` are false afterwards, also
    when there was history before.
  - Selection: a caret before, inside and after the changed text; an expanded
    selection; a caret exactly at an insertion; the `selection` argument;
    clamping when the new document is shorter.
  - Identical content is a no-op and notifies nobody. A delta that is not a
    document throws `ArgumentError` and changes nothing.
  - `onReplaceText` is not called. Listeners are notified once.
  - Interim text is cleared by default and kept with `keepInterimText: true`.
  - `replaceContentWithDocument` leaves `controller.document` identical to the
    object it was.
  - Above `maxDiffLength` the result is still the new content.
- **Tests, editor:** after one frame the editor shows the new text; an unfocused
  editor stays unfocused; a focused editor keeps focus, the text input log shows
  one set-editing-state with the new text and no show call; the scroll offset is
  unchanged; selection handles follow the mapped selection.

### Phase 5: renderer support for the overlay

- **Renderer:** `lib/src/label/render_magic_label.dart`,
  `lib/src/label/line_layout.dart`, the library file, `CHANGELOG.md`; tests
  under `test/label/`.
- **Done when:** R2 and R3 exist and every existing renderer test passes without
  edits.
- **Tests, in the renderer:**
  - A token with a bold span is wider than the same token without, and a kept
    token whose span changed cross-fades as a whole.
  - With a delegate, tokens sit at the delegate's offsets and the label has the
    delegate's size.
  - A transition: the first frame shows the `from` tokens at `fromOffsets` and
    the label at `fromSize`; a kept token is between its old and new place
    mid-way; a removed token fades first; a new token fades in after the slides
    when it lands where something moved; the height moves from old to new.
  - With `frameShifts`, a kept token whose block moved three lines slides; the
    same case without them jumps.
  - `offsetOf`, `isAnimating`, `finishAnimations`, `moveProgress` and `onFrame`.

### Phase 6: animated replace, text in paragraphs

- **Files:** `lib/src/editor/motion/line_snapshot.dart` (new),
  `lib/src/editor/motion/editor_motion.dart`,
  `lib/src/editor/widgets/proxy.dart` (`RenderParagraphProxy.hideText`),
  `lib/src/editor/editor.dart` (`RenderEditor`: overlay child, height taken from
  it), `lib/src/editor/raw_editor/raw_editor_state.dart`, the fork's
  `pubspec.yaml` (new pin); `test/editor/line_snapshot_test.dart`,
  `test/editor/animated_replace_test.dart`.
- **Done when:** a replace that changes words inside visible paragraphs
  animates, every segment is treated as changed (no shifted painting yet), and
  the state after the animation is identical to a non-animated replace.
- **Tests, snapshot:**
  - Token ranges cover the text in order. `sliceSpan` returns the merged style
    for plain, bold, link and header text, and two pieces for a half-bold word.
  - Token positions equal the paragraph's selection boxes.
  - With a real font loaded from the Flutter SDK cache (`FLUTTER_ROOT`), a line
    painted token by token equals the line painted whole, pixel for pixel.
  - A line with an embed, a line with superscript and a token broken across two
    visual lines are reported as not animatable.
  - The visible part of the editor inside a scrolled `SingleChildScrollView`.
- **Tests, replace:**
  - *Start hand-over.* In the first frame after the call, the changed paragraphs
    have `hideText` set and each overlay token sits where the paragraph had it
    before the call.
  - *Motion.* Mid-way, a kept word is between its old and new position, a
    removed word's opacity is falling, and a new word is not yet fully visible.
  - *End hand-over.* When the animation ends there is no overlay child, no
    paragraph has `hideText`, and sizes and paragraph texts equal those of an
    editor built directly with the new content.
  - *Height.* Sampled each frame, the editor's height moves monotonically from
    the old to the new value; the same for a document that gets shorter.
  - *`animate: false`* and *reduced motion*: the new state in one frame.
  - *Editing.* Typing a character mid-animation ends it in that frame and the
    character is in the document; a selection change alone does not end it; a
    second replace mid-animation ends the first and animates the second.
  - *Width.* Changing the editor's width mid-animation throws nothing and ends
    in the correct final layout.
  - *Focus and keyboard* as in phase 4, now with animation.
  - *Lifecycle.* Disposing the editor mid-animation leaks nothing; no paragraph
    stays hidden when the animation is cut short in any of the ways above.

### Phase 7: structure, still segments, tail flow-in, rewrite and limits

- **Files:** `lib/src/editor/motion/editor_motion.dart`,
  `lib/src/editor/motion/line_snapshot.dart`, `lib/src/editor/editor.dart`
  (`RenderEditor.paint` with shifts);
  `test/editor/animated_replace_structure_test.dart`.
- **Done when:** section 6.6 to 6.9 hold.
- **Widget tests:**
  - *Still segments.* A paragraph inserted above three unchanged ones: their
    paragraphs are never hidden, they are painted between their old and new top
    mid-way, and at their layout position at the end.
  - *Structure.* A line removed; two paragraphs merged; one split; a word moved
    from a paragraph into a list item keeps its token id and ends in the list
    style; a paragraph turned into a header. A block with one changed line has
    all its paragraphs in the overlay.
  - *Off-screen.* An editor taller than its viewport, with a change below the
    fold only: no overlay is created. With changes above and below the fold:
    only visible tokens are in the overlay.
  - *Tail flow-in.* With a tail showing, a replace whose new content contains
    the tail's words: the tail label is empty in the first frame, the overlay
    tokens for those words start at the tail's positions and end in the
    document, and no word is painted twice. The same with the caret in the
    middle of the document. With `keepInterimText: true` the tail stays and
    slides like a still segment.
  - *Rewrite.* When most of the visible text changes, all old tokens fade
    together and new tokens fade in one after another.
  - *Limits.* More tokens than `maxAnimatedTokens`: the new state in one frame.
    A changed line with an embed shows at once while its neighbours animate.

### Phase 8: demo completed, device pass, changelog

- **Files:** `example/lib/dictation_demo_page.dart`, `CHANGELOG.md` (under
  `[Unreleased]`), and R4 in the renderer if the measurements ask for it.
- **Done when:** the demo covers section 9 in full; in profile mode on one
  low-end Android phone and one tablet, streaming and a full-screen replace hold
  the frame budget or the limits have been lowered until they do; and the
  chosen value of `maxAnimatedTokens` is recorded in this document.

## 9. Demo page

`example/lib/dictation_demo_page.dart`, opened from the example's home page.

- **Layout.** One `SingleChildScrollView` with two `QuillEditor`s, each with its
  own `QuillController` and `scrollable: false`, with a heading between them, to
  mirror the consuming app. The second editor is the last section and receives
  the tail. A toolbar above them, and a control panel below.
- **Simulated stream.** A timer plays scripted utterances. For each, it sends
  four to eight non-final messages, each with the words so far and sometimes a
  changed earlier word, then one final message with punctuation and corrections.
  The simulator is a small class that emits `(text, isFinal)` records, so the
  page reads like the app's handler will.
- **Controls.**
  - Start and stop the stream.
  - What a final does: *insert at the caret* (`replaceText`, then
    `clearInterimText`), or *replace the document* (`replaceContent` with the
    current content plus the final text and corrections elsewhere in the text).
  - *Replace whole document*: cycles through prepared documents that differ in
    words, in structure (a paragraph becomes a list, two paragraphs merge, a
    header is added) and in length.
  - *Rewrite*: replaces with unrelated text, to show the rewrite fallback.
  - *Animate* on or off, for the `animate` argument.
  - *Read-only* on or off.
  - *Slow motion*, which sets `timeDilation`, to inspect the motion.
  - A line of status text showing `interimText`, the document length, the
    selection and whether undo is available, to make the "not in the document"
    rules visible.

## 10. Risks

1. **A public fork depending on a private repository.**
   *Trigger:* CI or a developer runs `flutter pub get` without access, or the
   decision is reversed later.
   *Reduction:* settle open question 1 before phase 0. Pin a commit. Give CI a
   read-only credential. All calls into the renderer are in two files, so moving
   to a copy later is mechanical.
2. **The renderer changes (R2, R3) break the transcript.**
   *Trigger:* edits to `_syncGlyphs`, `_adopt` or `_shape` change timing for
   existing users.
   *Reduction:* every addition is optional and off by default; the renderer's
   tests, including the pinned work counts, must pass unedited; R0 goes in on
   its own first.
3. **R3 turns out harder than designed.**
   *Trigger:* seeding a state and animating from it inside one layout conflicts
   with the label's batching or snap flags (`_pendingTokens`,
   `_snapNextLayout`).
   *Reduction:* phase 5 is done and tested inside the renderer before any fork
   code depends on it; the tail and the non-animated replace (phases 0 to 4) do
   not need it and are useful without it.
4. **Text shifts or flickers at a hand-over.**
   *Trigger:* decorations that span a space (link underline, background colour,
   strike-through), justified text, right-to-left text, fonts with unusual
   kerning.
   *Reduction:* plain, bold, mixed-size, centred and justified text matched in
   the spikes; lines that cannot match are not animated (6.1); the pixel test of
   phase 6 guards the common case. If the gap in decorations is noticeable in
   the demo, shape a token together with the space before it when that space is
   decorated.
5. **Text stays hidden.**
   *Trigger:* an animation that never reports its end: an exception while
   preparing, a muted ticker, a render object replaced mid-way.
   *Reduction:* one function clears all `hideText` flags and it runs when the
   label stops animating, when the layout no longer matches, on `detach`, and
   from a timer three seconds after the start; preparing runs inside
   `try`/`catch` that falls back to showing the content at once; phase 6 tests
   every way of cutting an animation short.
6. **Dropped frames in large transitions.**
   *Trigger:* hundreds of tokens fading at once, each in its own `saveLayer`; a
   full-screen rewrite on a tablet.
   *Reduction:* only visible, changed segments are in the overlay;
   `maxAnimatedTokens`; R4; measured in phase 8 before the limits are final.
7. **The diff is slow or coarse.**
   *Trigger:* very long documents; `diff_match_patch` reaching its one-second
   limit on the UI thread.
   *Reduction:* `maxDiffLength`; the demo includes a long document; if needed,
   pass a shorter time limit to the diff, which only makes the selection mapping
   coarser.
8. **Rewrite is chosen too often or too rarely.**
   *Trigger:* the label estimates "calm" text as if all changed tokens were one
   paragraph.
   *Reduction:* still segments are not in the label, so they never count; the
   demo has a rewrite case and a structure case to judge by eye; if needed, R3
   can accept the decision from the delegate, which knows the real positions.
9. **A replace interrupts IME composition.**
   *Trigger:* `replaceContent` while the user is composing (CJK input, or an
   underlined autocorrect word).
   *Reduction:* none in the editor; the same happens today when the app assigns
   a document. The app should not replace while the user is typing; see
   section 11.
10. **Screen readers hear text twice or hear interim churn.**
    *Trigger:* `RenderMagicLabel` exposes its text as a semantics label.
    *Reduction:* the overlay label is left out of semantics; the tail label
    keeps a plain label, which is not announced on change **[unverified]**.
11. **The ellipsis keeps frames running.**
    *Trigger:* interim text left showing while idle; a non-lazy scroll view
    paints the tail even when scrolled out of view, so the label does not know
    it is off-screen.
    *Reduction:* only the tail's own layer repaints; the app clears the tail
    when dictation stops; reduced motion disables the pulse.
12. **Selection lands somewhere unexpected.**
    *Trigger:* the diff's semantic clean-up turns small edits into one large
    delete and insert, which moves a caret inside that range to its start.
    *Reduction:* tests for a caret before, inside and after a change; the
    `selection` argument lets the app decide.

## 11. What the consuming app changes

1. Depend on the fork revision that contains these phases, and pin the renderer
   to the same commit the fork uses if the app also depends on it.
2. **Non-final utterance:** replace the loading cursor with
   `lastSectionController.setInterimText(wordsSoFar)`.
3. **Final, inserted at the caret:** keep the existing editing call, then call
   `clearInterimText()`.
4. **Final, whole document from the server:** replace
   `controller.document = Document.fromDelta(delta)` and "build a new
   controller" with `controller.replaceContent(delta)`. Pass `selection` when
   the caret should end after the dictated text.
5. **Loading saved content:** `controller.replaceContent(delta, animate: false)`.
6. **Listeners.** Subscriptions to `controller.changes` no longer need to be
   renewed after a replace, because the `Document` object stays. A listener that
   saves on every change now also sees the replace, with `ChangeSource.remote`,
   and can skip it.
7. **Undo.** After a replace the history is empty, as it was after assigning a
   document.
8. **Scrolling.** If the view should follow the interim text, the app scrolls
   its own scroll view. The tail is the bottom of the last section's editor.
9. **Dictation ends or is cancelled:** call `clearInterimText()`, otherwise the
   ellipsis keeps pulsing.
10. Do not call `replaceContent` in the middle of the user's typing if it can be
    avoided (risk 9).
11. Optionally set `QuillEditorConfig.interimTextStyle`.

## 12. Open questions, with recommended answers

Questions 1 to 4 need an answer before building starts.

1. **May the public fork depend on the private renderer by git reference?**
   The alternatives are to publish the label code as its own public package, or
   to copy it into the fork, and both make private source public.
   *Recommended:* yes, depend, pinned to a commit, with a read-only credential
   in the fork's CI. It is the only option that publishes nothing and can be
   undone. Add a licence to the renderer in any case.
2. **May the renderer be changed for this (R0, R2, R3, later perhaps R4)?**
   *Recommended:* yes. They are additions that default to today's behaviour, and
   the transcript gains styled tokens for free.
3. **What happens to the undo history on `replaceContent`?** It can be cleared,
   kept and rebased with `History.transform`, or the replace can become one undo
   step. You asked for no added undo steps, which rules out the third.
   *Recommended:* clear it. It is what the app gets today, it is predictable,
   and rebasing old steps onto regenerated text can undo into text the user
   never saw. `History.transform` exists **[read]** if you prefer rebasing; it
   was not tested for this use.
4. **Where exactly does the tail sit?** Below the last line as its own block, or
   continuing on the last line after its last word.
   *Recommended:* below, as its own block, starting on the last line only when
   that line is an empty paragraph. Continuing inside the last line would make
   the tail inherit that line's style (a heading, a list item) and would need
   the last paragraph laid out differently, which this design avoids. One
   consequence: when the editor shows its placeholder, the tail appears below
   the placeholder text. Say if the placeholder should hide while a tail shows.
5. **Which `ChangeSource` does a replace report?**
   *Recommended:* `ChangeSource.remote`, so that listeners can tell it from
   typing.
6. **What happens above the token limit?**
   *Recommended:* show the new content at once. A cross-fade of the whole editor
   is possible later if the jump is disturbing on large screens.
7. **Should a final that is inserted at the caret also animate, with the tail's
   words sliding to the caret?** The plan covers this only for `replaceContent`.
   The overlay does not care how the document changed, so a later
   `animateChange(() { … })` on the controller could wrap ordinary edits.
   *Recommended:* not in these phases. Until then the app can get the effect by
   building the new delta itself and calling `replaceContent`, at the price of
   the cleared history.
8. **Should an empty interim text show the ellipsis alone, as a "listening"
   sign?**
   *Recommended:* no; empty means cleared. It is easy to add later.

## 13. Verification record

Spikes, run on Flutter 3.47.9, in a scratch package that depended on both
repositories by path, then deleted:

| Spike | What was run | Result |
| --- | --- | --- |
| S1 | For 84 tokens of a styled document in a real `QuillEditor` with Roboto: shape each token alone from its sliced span and compare with the paragraph's boxes. | Largest width difference 0.11 px, largest character shift inside a token under 0.001 px, no token spanning two lines. |
| S1b | Paint a wrapped, mixed-style line once whole and once token by token at the reported positions; compare the pixels. | 0 of 36,000 pixels differed. |
| S3 | Visible part of a `RenderEditor` inside a scrolled `SingleChildScrollView`, through `getTransformTo` of the nearest viewport. | The expected rectangle. |
| S5 | `old.diff(new)` composed into the old `Document` with `history.ignoreChange` set, for six document pairs. | Delta and plain text equal the new document each time; no undo step. |
| S6 | `reconcileTokens` over two paragraphs turned into three, with and without a paragraph marker token. | Without markers every surviving word kept its id. With markers the word that crossed the break lost it. |
| S7 | `Glyph` and `GlyphPainter` driven from outside the package with a bold, large painter; both packages in one `pub get`. | Works; resolves. (The final design does not use these two classes directly.) |
| S8 | `controller.compose(diff)` on a mounted editor, then read the render tree before the next frame. | Paragraph texts and editor height were still the old ones; after one frame they were the new ones; a caret at 5 had moved to 10. |
| S9 | A render box that creates and adopts `RenderRepaintBoundary` → `RenderMagicLabel` with no widget, then streams words with the ellipsis, extends them and clears them. | Words faded in, the host's height followed frame by frame, and after clearing the height returned and the ticker stopped. |

Still unverified, in order of weight:

1. R3, the label's transition and delegate, exists only as a design.
2. Frame times on real devices, and therefore the values of
   `maxAnimatedTokens` and `maxDiffLength`.
3. That placing the tail's tokens at the old caret gives the flow-in when the
   caret is not at the end.
4. Right-to-left and mixed-direction lines.
5. How decorations across spaces look during the animation.
6. Semantics while a paragraph is hidden and while the labels show.
7. Rebasing the undo history, if question 3 is answered that way.
