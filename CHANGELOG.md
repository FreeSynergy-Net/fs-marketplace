# Changelog

Version = tag.

## Unreleased

- forms (AI-assisted by Claude Sonnet 5.5; Changed, breaking for the old header): `forms/M1-stock.toml` carries the new fsf header (`format = "fsf/1"`, `name` instead of `id`; the `schema`, `kind` and `exec` lines are gone), made by the migration script of the fsf wave; the old header is refused afterwards.

- The forms description opens against the real host (starter main 0.7.0, forms 0.9.0): the source scope names the sample record (`urn:fs-sample:single-record@1.3.0:1`) with a `[[sample.set]]`, and interim `[[message]]` rows show the words. Sample data only. Written with the help of Claude (Anthropic).
