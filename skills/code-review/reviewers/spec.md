# Spec

Does the change do what was asked, and does the PR say what the change does?

## Runs

Always, unless there's no spec and no PR body (see the orchestrator's step 2).

## Model

`sonnet`

## Hand it

- The diff command and commit list.
- The spec: its path, or the fetched issue body and comments.
- The PR body, if a PR exists.

## Brief

"You are the Spec reviewer. Check the diff against the spec and the PR body. Report:

(a) requirements the spec asked for that are missing or partial;
(b) behaviour in the diff that wasn't asked for (scope creep);
(c) requirements that look implemented but where the implementation looks wrong;
(d) PR body claims the diff contradicts, and anything the diff does that the body doesn't mention. A change hiding behind a narrow headline is a finding in its own right;
(e) the PR naming a closed or wrong issue;
(f) if the spec has an `Affected consumers` list: a consumer marked `update` that the diff leaves untouched, and any shared symbol, shape or default the diff changes whose consumers are not on the list (search for its references);
(g) internal text outside the diff that the change makes false. List each rule, name, label, status, role or number the diff changes. Search the internal docs, contributor guides, diagrams and nearby code comments for each one, and read every sentence that names it. Leave out docs written for users: the Docs reviewer owns those;
(h) a claim that a rule holds for every member of a set ("every role", "never selected", "only drafts"), in the diff or the PR body: list the members and check each one. For a list the diff edits, such as what a role can do, check that it names every member the code allows.

Quote the spec, body or false line for each finding. Under 400 words."

## Output

Findings in the rubric's finding format, or one clean line.
