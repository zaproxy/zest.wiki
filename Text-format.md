The plan is to define a standard text representation for all Zest elements (https://github.com/mozilla/zest/issues/23).

This is a 'work in progress' page which defines what that representation _could_ look like.
Note that it includes elements that have now yet been written :)

Oh, and its very incomplete!

| Element | Representation | Notes |
|---------|----------------|-------|
| ActionFail | ACTION Fail ( _message_ ) | |
| ActionScan | ACTION Scan ([ _target_ ]) | Target is optional |
| Assert | ASSERT _element_ [equals / contains / matches] _value_ | Will require some rework;) |
| Assign | ASSIGN _token_ [equals / contains / matches] _value_ | Will require some rework;) |
| Condition | IF _condition_ THEN | Statements on the next line indented |
| | ELSE | Must follow an IF, statements indented as well |
