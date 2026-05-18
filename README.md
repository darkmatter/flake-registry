# flake-registry

[Nix flake registry](https://nix.dev/manual/nix/latest/command-ref/conf-file#conf-flake-registry) (v2) for Dark Matter internal tooling.

| Short ref | Resolves to |
|---|---|
| `infra` | `github:darkmatter/infra` |
| `tools` | `github:darkmatter/tools` |
| `skills` | `github:darkmatter/skills` |
| `hermes` | `github:darkmatter/hermes` |
| `himitsu` | `github:darkmatter/himitsu` |
| `platform` | `github:darkmatter/platform` |
| `switchblade` | `github:darkmatter/switchblade` |
| `titan` | `github:darkmatter/titan` |
| `volt` | `github:darkmatter/volt` |

## Use

### Per-user (`~/.config/nix/nix.conf`)

```ini
flake-registry = https://raw.githubusercontent.com/darkmatter/flake-registry/main/registry.json
```

### NixOS / nix-darwin

```nix
nix.settings.flake-registry =
  "https://raw.githubusercontent.com/darkmatter/flake-registry/main/registry.json";
```

### Per-invocation

```bash
nix --flake-registry https://raw.githubusercontent.com/darkmatter/flake-registry/main/registry.json \
    run skills
```

## Add a flake

Append to `flakes[]` in [`registry.json`](registry.json), keep entries alphabetised by `from.id`, validate with `jq empty registry.json`.
