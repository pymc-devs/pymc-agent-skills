# pymc-agent-skills (retired)

This repository is no longer maintained. Use
[PyMC Labs’ pymc-modeling](https://github.com/pymc-labs/pymc-modeling)
for current PyMC, PyTensor, prior elicitation, and ArviZ skills.

If you added the old marketplace in Claude Code, remove it first:

```text
/plugin marketplace remove pymc-agent-skills
```

Then install the replacement:

```text
/plugin marketplace add pymc-labs/pymc-modeling
/plugin install pymc-core@pymc-modeling
```

If you installed standalone skills instead, remove the old copies before
following the [installation instructions](https://github.com/pymc-labs/pymc-modeling#install)
to avoid duplicate skills.
