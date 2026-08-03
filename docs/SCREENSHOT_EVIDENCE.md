# Screenshot Evidence

The README result screenshot is rendered by the real AuthKit Tkinter UI from a
deterministic, sanitized `DiagnosisReport`. It is not an AI-generated mockup and
does not run diagnosis against the maintainer's machine.

## Reproduce It

Install development dependencies, then run on Windows:

```powershell
python -m pip install -e ".[dev]"
python scripts\capture_readme_screenshot.py --force
```

The script writes `docs/assets/authkit-codex-proxy-result-v1.png`.

## Data Boundary

- `203.0.113.24` is documentation-only TEST-NET-3 space.
- Proxy ports `7890` and `9999` are synthetic sample values.
- No current username, hostname, credential, public IP, customer name, or live
  network result is captured.
- The rendered workflow is an implemented Case A proxy-port mismatch with the
  existing `sync-system-proxy` repair metadata.

The script disables startup network collection for the capture process so live
machine facts cannot overwrite the sanitized report before the image is saved.
