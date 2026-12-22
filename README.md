# litorch-ide

Qt 6 OOP GUI toolkit, Matplotlib-style plotting, self-hosted IDE, and remote GPU session monitor for LiTorch.

Part of the [LiTorch](https://github.com/ylecun/litorch) package ecosystem.

## Install via `lipip`

```bash
# Install the entire litorch-ide bundle:
./lipip install gh:ylecun/litorch-ide

# Or install any single package (with optional --sys-deps for native C++ extensions):
./lipip install gui --sys-deps
```

## Included Packages (4)

- `packages/gui` — `./lipip install gui`
- `packages/plot` — `./lipip install plot`
- `packages/ide` — `./lipip install ide`
- `packages/remote_session` — `./lipip install remote_session`

## Running Tests

After installing into LiTorch (`./lipip install gh:ylecun/litorch-ide`), run any test script with `litorch tests/test_<pkg>.scm`.

## License

Apache License 2.0 — see [LICENSE](LICENSE).
