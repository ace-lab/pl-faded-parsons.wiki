A `pl-faded-parsons` element presents the student with a chunk of code
in which the lines are scrambled and must be placed in the correct
order (Parsons problem).  Some lines may also have blanks substituted for variable
names, keywords, etc. (hence Faded Parsons).

The instructor provides the reference solution, information regarding
what to "fade" and by how much, and one or more tests that are run to
evaluate the student's answer.

## Formatting
* Provided code lines
  * Provided as either (1) the only text in the `<pl-faded-parsons>` element, 
    (2) under the `<code-lines` child element to `<pl-faded-parsons>`, or (3) 
    in `code_lines.py` under the `serverFilesQuestion/` sub-directory of the question.
  * This should be the code that will be scrambled and shown to the student, 
    including `!BLANK` wherever a blank should occur (so technically these lines 
    are not valid Python/Ruby). Order doesn't matter. 
  * If a line has a comment of the form `#0given`, this means that that line should pre-populate the "solution" box at indent level zero (no
indent; subsequent indent levels are 1, 2, etc.)

* `test.py` - test cases to run against student code, with the single
entry point `test()`.  TBD we have to talk about how the grader generates output.
If we use the existing PL external Python grader (would be nice if it
just worked), it must generate its results in [this
format](https://prairielearn.readthedocs.io/en/latest/externalGrading/#grading-result). 
TBD can we control which test cases get run in  `test()` so we can
have (eg) hidden cases for exams, to be used after the student has
used the "basic" test cases for debugging?

* `solution.py` - This is what's shown to students on the solution
page for the problem if appropriate, but it doesn't affect
autograding.  This can be rendered, eg, as part of a
`pl-answer-panel` or similar feedback mechanism.

* `solution_notes.md` - If present, these comments/notes are displayed
along with the reference solution.  Markdown is allowed.

#### Attributes

Attribute | Type | Default | Possible Values | Description
--- | --- | --- | --- | ---
`language`       | string  | "py"       | "py", "rb" | Language the problem is in, given as the filename extension for files in that language. If `format="bottom"` is specified, this determines what syntax highlighting to apply to the text in `pre-text` and `post-text`.
`format`         | string  | "right" | "right", "bottom", "no-code" | Specifies where the submission box for lines is placed relative to the source tray. If `no-code` is specified, the source tray is hidden and the lines are put into the submission box. If using `bottom` or `no-code`, the `pre-text` and `post-text` sub-fields may be provided as child elements of `pl-faded-parsons` to precede or succeed the submission box with formatted code. If you use either of these fields, the lines scrambled to the student must be in a child element called `code-lines` (see below example) or in `code_lines.py` (see "Provided code lines" above).
`line-order`     | string  | "alpha"    | "alpha", "random", "fixed" | How to display the lines of code to the student: `alpha` (alphabetical order), `fixed` (in the order they are provided), or `random`.
`partial-credit` | boolean | false      | "false", "true" | Whether to give partial credit; see below.
`answers-name`   | string  | "fp"       | any `string` | Name of answers dict, only matters if >1 Faded Parsons element in same question


#### Sample element

TBD: replace this with a screenshot of the element in action; the png
file should eventually go in `PrairieLearn:PrairieLearn/docs/elements/pl-faded-parsons.png`

![](elements/pl-faded-parsons.png)

Horizontal format:
```html
<pl-question-panel>
  The problem prompt and description of the question goes here.
</pl-question-panel>

<pl-faded-parsons>
  You can put additional text here if you like, but the actual Parsons
  code boxes etc will be rendered automatically.
</pl-faded-parsons>
```

Vertical format:
```html
<pl-question-panel>
  The problem prompt and description of the question goes here.
</pl-question-panel>

<pl-faded-parsons format="bottom">
  <pre-text>
    Any text to preface the submission box
  </pre-text>
  <code-lines>
    Lines that the student can use to construct their solution
  </code-lines>
  <post-text>
    Any text to succeed the submission box
  </post-text>
</pl-faded-parsons>
```


#### Example implementations




#### See also

- [`pl-order-blocks` for simple/non-coding problems involving putting things in order](#pl-order-blocks)