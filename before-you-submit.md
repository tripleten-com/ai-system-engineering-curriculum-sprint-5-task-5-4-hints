# Before you submit

The basic checks confirm that the system runs: CI is green with `poe verify` and the secret scan is clean. They don't judge whether your work is right, and they don't read the rest of your submission. Your instructor reads your pull requests and evidence notes with four questions. Ask them of your own work first.

## Is everything there that no check reads?

- Does your pull request add or change at least one test under `tests/student/`?
- Is your evidence note at `docs/capstone/task-04.md`, and does each of its three headings, **What I built**, **How I checked it** and **What I'd defend**, have text under it?
- Does `poe demo` run the vaccine exception end to end from a fresh start of the stack and finish with its run summary?
- Is the CI workflow file exactly as the template supplied it?

<details><summary><code>poe demo</code> stopped passing</summary>

Did this Task change a file the demo reads, such as a script? Run the demo before and after your changes and compare where each run ends.

</details>

## Did you meet the Task's requirements?

- Does your document have all six sections, with the tool contract's names exactly as the lesson fixes them?
- Does every value in your configuration come from one of the platform's lists, and can you name which one?
- Does the loader refuse a missing field, an unknown field, an unknown value, a limit below one and approval turned off?
- Does `poe authority-check`, or your equivalent, pass on the committed file, and does `poe demo` still pass?

## Did you explain your design choices?

- Does your note say why you chose your limit and your two lists?
- Does it say which services the tool may reach, who owns an escalated exception, and what rollback doesn't undo?
- Does it say how you store reason codes, and why?

## Can your tests fail when the code is wrong?

- Does each refusal test assert the field name in the error?
- Did you remove a rule once and see its test fail?

## Did you state the limits of what your checks show?

- Does your note say what the loader can't tell you: whether the boundary itself is right?
- Is every prohibition kept by the system, and does your note say how?
