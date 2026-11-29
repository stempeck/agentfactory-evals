# agentfactory-evals

Open-source evals for [agentfactory](https://github.com/stempeck/agentfactory) agents.

## Intent

Answer one question with evidence: **what is the best way to make each agentfactory agent faster
without reducing the quality of what it produces?**

An agent's speed and quality depend on the model it runs on, the thinking level, and its formula.
This project runs agents on real, mechanically graded tasks under different settings and records
how long each run took, what it cost in tokens, and whether the result was correct. A change is
then adopted on evidence, not on instinct.

## Scope

- Only agents that ship with the open-source agentfactory.
- Tasks will be real issues that have a merged fix and tests, graded by running the tests. No
  judge model.
- This repository holds code, eval definitions and result tables. Raw agent transcripts are not
  published: they carry the account identifiers of whoever ran them.

## Status

Early. The requirements are being defined; nothing runs yet.

## License

MIT. See [LICENSE](LICENSE).
