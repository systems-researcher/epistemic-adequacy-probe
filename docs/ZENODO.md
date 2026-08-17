# Depositing this artefact on Zenodo

Purpose: give the **artefact** a DOI of its own, distinct from the companion
paper's `10.1145/3822455.3838783`. That makes the harness, instrument, and
results independently citable and permanently resolvable even if this GitHub
organisation is renamed or removed.

Zenodo is run by CERN and funded by the EU. Deposits are free and permanent.

## Before you start

The existing `v0.1.0` tag points at commit `0e36e44`, which is the
**anonymised** version published for double-blind review. Do not deposit that
tag: the archive is immutable, so it would permanently publish a record with
the authors removed. Deposit a new release cut from the current, de-anonymised
`main` instead.

## One-time setup

1. Sign in at <https://zenodo.org> using the **systems-researcher** GitHub
   account (Log in with GitHub), and authorise Zenodo.
2. Go to <https://zenodo.org/account/settings/github/>.
3. Find `systems-researcher/epistemic-adequacy-probe` and switch the toggle
   **On**. If it is not listed, use *Sync now*; the repository must be public.

Zenodo now watches the repository and archives every future GitHub release.
It does not retroactively archive releases created before the toggle was
switched on, which is why the order below matters.

## Cutting the release

With the toggle already on, from a clean, pushed `main`:

```bash
# confirm the working tree is clean and pushed first
git status
git log --oneline -1

gh release create v0.2.0 \
  --repo systems-researcher/epistemic-adequacy-probe \
  --title "v0.2.0" \
  --notes-file CHANGELOG.md
```

Zenodo picks the release up within a few minutes and mints two DOIs:

- a **version DOI**, pinned to `v0.2.0`
- a **concept DOI**, which always resolves to the latest version

Cite the concept DOI in `CITATION.cff` so the reference stays valid across
future releases.

## After the DOI is issued

1. Uncomment the `identifiers:` block in `CITATION.cff` and insert the concept
   DOI.
2. Add a `@software{...}` entry beside the existing `@inproceedings{...}` in
   the cite block of `docs/index.html`, and add the DOI to the footer.
3. Add the Zenodo DOI badge to `README.md`:

   ```markdown
   [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.XXXXXXX.svg)](https://doi.org/10.5281/zenodo.XXXXXXX)
   ```

4. Check the Zenodo record's metadata: authors, ORCIDs, and licence are read
   from `CITATION.cff`, but confirm the licence shows the dual MIT / CC-BY-4.0
   split and that all three authors appear with their ORCIDs.

Note that `docs/index.html` is subject to the repository's CI check on external
hosts. `zenodo.org` and `doi.org` links in the landing page must be reflected in
the allowlist in `.github/workflows/validate.yml`.
