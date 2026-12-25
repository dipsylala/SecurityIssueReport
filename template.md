# [What an attacker can do, and in which product]

<!--
One report per flaw, with no mention of other flaws.
Replace everything in [brackets]. The notes in these comments do not show when the file is rendered.
Title example: "Remote crash in ExampleServer when a client disconnects early"
-->

| | |
|---|---|
| Product | [project link], [component] |
| Affected | [branch] `[commit]` ([commit date]), [releases], confirmed by running them on [platforms]. [Older versions that have the same code but were not run.] |
| Primary CWE | CWE-[number] [name] |
| Related CWE | CWE-[number] [name] |
| Suggested CVSS 3.1 | [score] [severity], `AV:/AC:/PR:/UI:/S:/C:/I:/A:` |
| Login needed | [None, or the role needed] |
| Reporter | [your name] |

## Summary

<!-- Three or four sentences. Who is the attacker, what do they send or do, what goes wrong, and what is the result? -->

## Who is affected

<!--
- Which setups are exposed? Is the feature on by default?
- What limits the impact? For example build options, network access or an unusual configuration.
- What have you not shown? For example "Only a crash has been shown; code execution was not attempted."
-->

- [Affected setup]
- [Limit on the impact]

## Cause

<!-- Name the file and function, then the missing or wrong check. Number the steps from the attacker's input to the failure, and quote only the lines that matter. -->

The fault is in `[path/to/file]`, in `[function()]`.

1. [What the attacker sends]
2. [What the code does with it]
3. [Where it fails, as `file:line`]

```text
[the lines at fault]
```

<!-- If a published advisory or recent fix looks similar, name it here and say why this flaw is different. If there is none, delete the next line. -->

[Advisory ID] is a different flaw: [difference]. [Branch] with that fix is still affected.

## Requirements

<!-- Everything needed to run the scripts: tools, versions, free ports, accounts, network access. -->

- [Tool or dependency]
- [Free port, account or setting]

macOS: `brew install [packages]`

<!-- Say what was run where, including what was not run. -->

`reproduce.sh` was run on [platform] against [versions], and on [platform] against [versions].

## Reproduce

<!-- Start with the shortest path. Say what the target needs, what the PoC does and how to read the result. -->

`poc.py` runs against a target that is already started. It takes [arguments and defaults], checks that the target answers, triggers the flaw, then checks again.

```bash
[command that starts the target]

python3 poc.py [arguments]
```

The exit code is 1 if [the attack worked], 0 if [the target was not affected] and 2 if it could not be tested.

To run the whole test on one machine, use `reproduce.sh`. It [downloads, builds and starts the target] and runs `poc.py` against it.

```bash
bash reproduce.sh [version]          # [expected result]
bash reproduce.sh [version] fixed    # [expected result with fix.patch applied]
```

`sample-output.txt` has the output of these runs.

## Evidence

<!-- One screenshot of the flaw and one of the same attack against the fixed version. Say what each one shows. -->

[What happens to the target]:

![Description of the failure](screenshots/crash.png)

With `fix.patch` applied, the same attack [result]:

![Description of the fixed result](screenshots/fixed.png)

<!-- Say how, when and on which version the screenshots were taken, and whether any output was cut or filtered. -->

The screenshots show live runs on [platform] against [branch] `[commit]` on [date]. [Anything cut or filtered.]

## Fix

<!-- What should change, in a sentence or two, then what you tested. Check that normal use still works, not only that the attack fails. -->

[The change]

`fix.patch` makes this change against [branch] `[commit]`. With it applied, [the attack result] and [the normal use you checked] still works.

## Workaround

<!-- What can users do before a fix is released? Test it, or say that it is untested. If there is none, say so. -->

[Setting to change, feature to turn off or access to limit]

## How it was found

<!-- The method that found this flaw, and how you confirmed it. -->

[Method], and confirmed by [how].

<!--
Before sending, then delete this block:
- [ ] No [brackets] left
- [ ] Published advisories and the issue tracker checked for duplicates
- [ ] Flaw retested on the latest commit
- [ ] CWE names and the CVSS score checked
- [ ] Fix tested on its own
- [ ] Folder has report.md, poc.py, fix.patch, reproduce.sh, sample-output.txt and screenshots
- [ ] Build folders left out of the zip
- [ ] No personal paths, hostnames or hidden image tags
- [ ] Any AI disclosure is in the covering email
- [ ] Sent to the project's private security contact
-->
