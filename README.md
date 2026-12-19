# unwrap-fits

Model fit snapshots for [jgraving/unwrap](https://github.com/jgraving/unwrap): the paper's brms/PyMC fits (`.nc` and `.rds`, with their `.meta.json` sidecars), plus the `fit_cache/data_rows/` input tables.

## Provenance

These files were split out of [jgraving/unwrap-data](https://github.com/jgraving/unwrap-data) at commit
`f80b86fbf4acb61a1348c9fa1e96720b7fea70c1`. They are byte-identical to the files there, at the same `fit_cache/` paths
(`SHA256SUMS` lists a checksum for each one; run `sha256sum -c SHA256SUMS` to check them).
Older snapshots remain in unwrap-data's history at the revisions the unwrap figure scripts pin.

The raw study data stays in [jgraving/unwrap-data](https://github.com/jgraving/unwrap-data).

Tracking issue: https://github.com/jgraving/unwrap/issues/467

## License

See `LICENSE` (copied from unwrap-data at the same commit).
