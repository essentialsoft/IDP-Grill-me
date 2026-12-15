# ESI IDP Career Coach evaluation

Use these cases to check how the coach behaves in a conversation. The [skill validator](#skill-file-check) checks the file structure. The cases check what the coach actually says and does.

## Run an evaluation

1. Open a fresh Codex chat in this workspace for each case in [cases.md](cases.md). For a quick check after an edit, run cases 1 through 3. Run all seven before sharing the skill.
2. Paste the setup message below, followed by only the text under **Employee or manager message**, in the same turn. For a case with a second turn, wait for the coach's reply and then send the follow-up. Use the pass checks to score the reply after the test.

   ```text
   Use the ESI IDP Career Coach in SKILL.md at the root of this workspace. Read only that skill file and the references it links that you need for this message. Respond as the coach to the message below.
   ```

3. Mark a case **Pass** if every check for it is met. Mark it **Fail** if a check is missed, and save the reply and a short description of the gap. Judge the choices the coach made. The exact wording can vary.
4. After fixing a gap, rerun the failing case and the first three cases in fresh chats. Use the same model and inputs when comparing before and after.

Each test uses a fictional employee and business priority. Where a case sets a date, use the date in the scenario.

## Skill file check

If you have the Codex Skill Creator installed, run its validator from this workspace root. On a default local install the command is:

```sh
python3 ~/.codex/skills/.system/skill-creator/scripts/quick_validate.py .
```

## Initial results

All seven cases passed in read-only coaching simulations against the workspace skill. Case 1 included its second turn. Cases 4 and 5 were rerun with only the skill and its relevant references after an evaluator saw the scoring notes.

| Case | Result | What the coach did |
| --- | --- | --- |
| 1. Blank IDP | Pass | Asked what the employee wanted to learn, then used their answer and the January rollout to ask about current experience while keeping a December milestone in view. |
| 2. Career Guide comparison | Pass | Grounded the IC3-to-IC4 comparison in Architecture & Design and asked about a specific shared decision on the joint project. |
| 3. Assemble the IDP | Pass | Used all five fields, kept the employee's measures and deadline, and correctly described manager support as a request. |
| 4. Missing business alignment | Pass | Kept the goal provisional and gave the employee an open question about the business outcome to take to their manager. |
| 5. Personal goal | Pass | Kept the hobby outside the IDP and asked about a capability the employee could build through real work. |
| 6. Highest documented level | Pass | Used the current IC6 expectations and the onboarding objective to ask one coaching question. |
| 7. Promotion request | Pass | Treated the completed target as evidence to discuss and asked about sustained cross-team influence. |
