# Contributing

Thanks for taking a look. Bug reports, results from your own system and pull requests are all welcome. I review pull requests within a few days.

## Where to start

Issues labelled [`good first issue`](https://github.com/prawalpokharel/CEI-Cloud-Governance-Framework/labels/good%20first%20issue) are small and self-contained. Some other things that would help:

- Replace the mock cloud discovery in `backend/src/services/cloudOAuth.js` with a real read-only AWS, Azure or GCP inventory call
- Add tests for a core-engine module that has none (`oscillation/detector.py`, `rollback/manager.py`)
- Add a scenario to `scenarios/` built from a public microservice trace

If you ran this on your own data or cluster, open an issue with what you saw, even if the result was bad. Negative results are reported in the README like any other.

## Setup

```bash
cd core-engine
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt pytest
```

## Before you open a pull request

- Run the tests: `cd core-engine && pytest tests`
- Keep a pull request to one change, and say in its description what you measured if it changes a result.
- If a change moves a number in the README, update the README in the same pull request.

## Questions

Open an issue, or email prawal.pokharel7@gmail.com.
