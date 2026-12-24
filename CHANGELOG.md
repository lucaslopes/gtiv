# Changelog

## 1.0.1

- Update the visualization's development server to Vite 8.3.8 for
  [GHSA-p4f5-76q4-ffq7](https://github.com/advisories/GHSA-p4f5-76q4-ffq7).
  The web lock resolves Rolldown 1.2.19.
- Build the optional Rust extension with PyO3 0.29.3 for
  [RUSTSEC-2026-0176](https://rustsec.org/advisories/RUSTSEC-2026-0176.html)
  and [RUSTSEC-2026-0177](https://rustsec.org/advisories/RUSTSEC-2026-0177.html).
  Rebuild the extension to pick up these fixes.
- Require Pillow 13.0.0 or later for Matplotlib, including installations
  from the wheel and source archive. Pillow 13.0.0 still carries
  [GHSA-rr9w-vmjp-9cg9](https://github.com/advisories/GHSA-rr9w-vmjp-9cg9).
  The affected integer division and modulo operations require Pillow's
  ImageMath module. GTIV and its plotting dependency Matplotlib do not
  call ImageMath.
- Pin workflow actions to reviewed commits, schedule weekly grouped
  dependency updates and check the regenerated Rust parity fixture
  against the committed data before deploying the visualization.
