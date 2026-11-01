# UI Numeric Input

Use for numeric-only WPF or Avalonia fields, including integer years and decimal amounts. Excludes display formatting and unrestricted expression editors.

## Editing contract

Reject invalid edits before insertion. Do not repair text in TextChanged, restore old Text, or coerce an already changed property: text, caret and undo state can diverge.

Define the editing grammar from the field's workflow: digits, signs, separators, grouping, precision, whitespace, empty text and partial values. Distinguish valid editing states from complete values accepted on save.

Accept the whole proposed edit or cancel it without changing text or selection. Preserve deletion, navigation, selection and undo/redo.

Verify input and clipboard routes against the installed framework version. The patterns below are not drop-in controls. If APIs or the executable UI cannot be inspected, report that limit and distinguish inspected behavior from tested enforcement.

Keep save validation independent of input filtering; assignments and imports bypass input events. Validate parsing, range and precision against the current input. For money, use decimal arithmetic and reject overflow or fractional minor units without rounding. Never silently save a previous valid value.

## Candidate validation

Validate the result of replacing the selected range, not just the incoming characters:

```text
start = min(selectionStart, selectionEnd)
end = max(selectionStart, selectionEnd)
candidate = text[0:start] + incoming + text[end:]
accept = candidate satisfies the editing grammar
```

For a nonnegative decimal, a typical grammar allows ASCII digits and at most one separator. If dot and comma are both accepted, count them together: `1,2.3` is invalid. Allow empty text for clearing; a separator alone may be a valid editing state, but save requires a complete number.

Use ASCII digit checks when the parser expects ASCII; char.IsDigit accepts other Unicode digits. Explicitly choose whether to reject or trim pasted whitespace. Allow grouping and expressions only when required by the field.

## WPF

- Handle TextBox.PreviewTextInput and set e.Handled for invalid candidates. Checking only incoming characters suffices for a digits-only grammar; separators and other positional rules require the full candidate.
- Handle DataObject.Pasting separately. Read Unicode text, validate its candidate, and call CancelCommand for invalid or unsupported data. If trimming is allowed, provide the validated text through the paste data object and format.
- Set AllowDrop=False to close an otherwise unhandled drag/drop route. For grammars that exclude composition, consider InputMethod.IsInputMethodEnabled=False; retain composition where required.

## Avalonia

- In a TextBox subclass, override OnTextInput(TextInputEventArgs): mark invalid candidates handled and return before base.OnTextInput; call base for valid input. Attached handlers must run in preview/tunnel before the TextBox class handler; bubbling may be too late.
- When subclassing only for behavior, preserve the TextBox theme with StyleKeyOverride and verify rendering and focus with the application's theme.
- Handle TextBox.PastingFromClipboard separately; default paste may bypass OnTextInput. Cancel default paste before awaiting clipboard access, then validate against the current text and selection. Insert accepted text through SelectedText or another supported normal edit API.
- Mutate controls on the UI thread. After awaiting clipboard access, recheck attachment, editability (including IsReadOnly) and selection. Handle clipboard failures through framework-supported handling without unhandled async-void exceptions or logging clipboard contents.
- Disable unhandled drag/drop with DragDrop.SetAllowDrop. Where supported, InputMethod.SetIsInputMethodEnabled can disable composition for strict ASCII numeric fields.

TextInputOptions.ContentType=Number is a keyboard/input-method hint. NumericUpDown may accept temporary invalid text before validating or restoring it. CoerceText can leave presenter/caret updates using the proposed text. None alone proves that invalid text is blocked before insertion.

## Verification

Exercise real keyboard text events and clipboard paste through the project's UI harness. Add a manual interaction check when the executable UI is available.

| Case | Required observation |
| --- | --- |
| Letters alone or mixed with digits, such as `asdfa2323` | Entire insertion rejected; no text-property change |
| Digits at the beginning, middle and end | Correct text and caret |
| First, repeated and mixed separators | Only grammar-valid candidates accepted |
| Replace all text or an existing separator; reversed selection | Candidate replaces the selected range |
| Backspace, Delete, clearing, navigation, undo/redo | Normal editing; rejected edits add no repair operation |
| Valid/invalid paste, including whitespace | Same grammar as typing; rejection preserves selection |
| Focus loss, Enter and save after invalid input | No invalid or stale value persisted |
| Invalid programmatic Text, overflow, fractional minor units | Save validation rejects independently of input events |
| Theme and focus | Field remains visible, styled and focusable |

In Avalonia headless tests, Window.KeyTextInput exercises input routing; assigning Text does not. Count TextProperty changes to prove rejected text never entered the control. Await clipboard completion through deterministic synchronization; a single dispatcher drain may not finish asynchronous work.
