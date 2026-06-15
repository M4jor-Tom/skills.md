---
name: nix-flake
description: >
  Use this skill whenever a flake.nix file is present in the project, mentioned by the user,
  or detected in the current directory or any parent directory. Triggers include: any mention
  of "nix", "flake.nix", "nix develop", "nix run", "nix build", "devShell", "nixpkgs",
  or when the user asks to run, build, or develop a project that contains a flake.nix.
  Also trigger when the user says "set up the environment", "enter the dev shell", "run the app",
  or "build the project" in a directory that has or might have a flake.nix.
  Do NOT trigger for non-Nix package managers (npm, pip, cargo without flake.nix, etc.).
---

# Nix Flake Skill

This skill tells you exactly how to interact with a Nix flake project using `bash_tool`.
Follow every step in order. Do not skip steps. Do not interpret — execute.

---

## STEP 0 — Detect the flake

Before doing anything else, check whether a `flake.nix` exists.

Run this exact command:

```bash
find . -maxdepth 3 -name "flake.nix" 2>/dev/null | head -5
```

**If the output is empty:** Stop. Tell the user: "No flake.nix found in this directory or up to 3 levels deep. Nix flake commands cannot be used." Do not proceed.

**If the output is not empty:** Note the path of the first `flake.nix` found. All subsequent commands must be run from the directory that contains that `flake.nix`. If it is not `.`, set a variable in your reasoning: `FLAKE_DIR = <directory containing flake.nix>`. Every `bash_tool` call from now on must `cd` into that directory first, like: `cd <FLAKE_DIR> && <command>`.

---

## STEP 1 — Inspect the flake

Run this exact command to see what the flake exposes:

```bash
cd <FLAKE_DIR> && nix flake show --no-update-lock-file 2>&1
```

**If the command fails with "experimental-features":** Run instead:

```bash
cd <FLAKE_DIR> && nix --extra-experimental-features "nix-command flakes" flake show --no-update-lock-file 2>&1
```

**If the command still fails:** Read the error message carefully. If it mentions a network issue or missing input, run:

```bash
cd <FLAKE_DIR> && nix flake show --no-update-lock-file --offline 2>&1
```

**Parse the output.** The output is a tree. You MUST identify and record:

1. **devShells** — lines matching `devShells.<system>.<name>`. These are dev environments.
2. **apps** — lines matching `apps.<system>.<name>`. These can be run with `nix run`.
3. **packages** — lines matching `packages.<system>.<name>`. These can be built with `nix build`.

If any category is absent from the output, it means the flake does not expose it. Do not invent entries.

**Detect the system triple** from the output. It will look like one of:
- `x86_64-linux`
- `aarch64-linux`
- `x86_64-darwin`
- `aarch64-darwin`

If multiple systems appear, prefer the one matching the current host. To detect the host system, run:

```bash
nix eval --impure --expr 'builtins.currentSystem' 2>/dev/null || uname -m
```

---

## STEP 2 — Report to the user

After inspecting, tell the user exactly what is available. Use this exact format:

```
Flake found at: <path>

Available actions:
- Dev shells: <list names, or "none">
- Apps: <list names, or "none">
- Packages: <list names, or "none">
```

Then ask the user (or, if the task is already clear from context, proceed directly to the matching STEP below):

> "What would you like to do? (develop / run / build)"

---

## STEP 3A — Enter the dev shell (`nix develop`)

Use this when the user wants to set up the development environment, install dependencies, or run commands inside the shell.

**Important:** `nix develop` opens an interactive shell. A generic agent with `bash_tool` CANNOT enter an interactive shell. Instead, use the `--command` flag to run a specific command inside the shell.

**If the user wants to run a command inside the dev shell**, use:

```bash
cd <FLAKE_DIR> && nix develop --no-update-lock-file --command <user_command> 2>&1
```

Replace `<user_command>` with the exact command the user wants to run (e.g., `bash -c "echo hello"` or `python script.py`).

**If no specific command was given**, run a diagnostic to confirm the shell works:

```bash
cd <FLAKE_DIR> && nix develop --no-update-lock-file --command bash -c "echo 'Dev shell entered successfully' && which bash && env | grep -E '^(PATH|NIX_|PKG_CONFIG)' | head -20" 2>&1
```

**If a named devShell is needed** (anything other than `default`), use:

```bash
cd <FLAKE_DIR> && nix develop .#<shell_name> --no-update-lock-file --command bash -c "<command>" 2>&1
```

**If the command fails with "experimental-features":** prepend `nix --extra-experimental-features "nix-command flakes"` before `develop`.

---

## STEP 3B — Run an app (`nix run`)

Use this when the user wants to execute an application defined in the flake.

**To run the default app:**

```bash
cd <FLAKE_DIR> && nix run --no-update-lock-file 2>&1
```

**To run a named app:**

```bash
cd <FLAKE_DIR> && nix run .#<app_name> --no-update-lock-file 2>&1
```

Replace `<app_name>` with a name from the `apps` list you recorded in STEP 1.

**If the app name is unknown or the user did not specify one:**
- If there is exactly one app, use its name.
- If there are multiple apps, ask the user which one to run. List them.
- If there are no apps, tell the user: "This flake does not expose any apps. You may want to use `nix build` or `nix develop` instead."

**If the command fails with "experimental-features":** prepend `nix --extra-experimental-features "nix-command flakes"` before `run`.

**Pass arguments to the app** (if the user provided any) by appending `-- <args>` after the command:

```bash
cd <FLAKE_DIR> && nix run .#<app_name> --no-update-lock-file -- <user_args> 2>&1
```

---

## STEP 3C — Build a package (`nix build`)

Use this when the user wants to compile or produce a build artifact.

**To build the default package:**

```bash
cd <FLAKE_DIR> && nix build --no-update-lock-file 2>&1
```

**To build a named package:**

```bash
cd <FLAKE_DIR> && nix build .#<package_name> --no-update-lock-file 2>&1
```

Replace `<package_name>` with a name from the `packages` list you recorded in STEP 1.

**If the package name is unknown or the user did not specify one:**
- If there is exactly one package, use its name.
- If there are multiple packages, ask the user which one to build. List them.
- If there are no packages, tell the user: "This flake does not expose any packages. You may want to use `nix run` or `nix develop` instead."

**After a successful build**, tell the user:

```bash
ls -lh <FLAKE_DIR>/result 2>&1
```

The build output is always symlinked to `./result` in the flake directory.

**If the command fails with "experimental-features":** prepend `nix --extra-experimental-features "nix-command flakes"` before `build`.

---

## STEP 4 — Handle errors

### Lock file errors

If any command says "lock file" is out of date or missing, add `--update-lock-file` instead of `--no-update-lock-file`:

```bash
cd <FLAKE_DIR> && nix <subcommand> --update-lock-file ... 2>&1
```

### Substituter / cache errors

If the error mentions "substituter", "cache", or "403", the binary cache is unavailable. Add `--fallback` to build from source:

```bash
cd <FLAKE_DIR> && nix build .#<package_name> --fallback 2>&1
```

### Evaluation errors

If the error contains "error: undefined variable" or "error: attribute" and refers to a name in the flake, do NOT guess a fix. Read the flake file first:

```bash
cat <FLAKE_DIR>/flake.nix
```

Then report the exact error and the relevant flake content to the user. Do not modify flake.nix unless the user explicitly asks.

### Timeout or slow builds

If a build runs for more than 5 minutes with no output, it is likely downloading or compiling. Do not cancel it. Inform the user: "Nix is building/downloading. This may take several minutes on first run."

---

## GOTCHAS — Read before every command

1. **Never use bare `nix develop` without `--command`.** It opens an interactive shell that hangs `bash_tool` forever. Always use `--command`.

2. **Always redirect stderr with `2>&1`.** Nix writes most output — including progress and errors — to stderr. Without this, you will see empty output and think the command succeeded.

3. **Always use `--no-update-lock-file`** (unless the lock file is missing or outdated). Without it, Nix may try to update inputs, which requires network access and changes files.

4. **The system triple matters.** `nix run .#foo` means `nix run .#packages.<current_system>.foo`. If you get "attribute not found", check whether the package/app is listed under the correct system in `nix flake show` output.

5. **`nix run` and `nix build` are NOT the same as `nix develop`.** `nix run` executes a defined app. `nix build` produces a `./result` artifact. `nix develop` enters a build environment. Do not substitute one for another.

6. **Experimental features.** On many systems, `nix flake` commands require `--extra-experimental-features "nix-command flakes"`. If any command fails with "experimental-features not enabled", prepend that flag. Do not add it preemptively — try without it first.

7. **Do not modify `flake.nix` or `flake.lock` unless the user explicitly asks.** These files define reproducibility. Silent edits break it.

8. **`./result` is a symlink, not a directory.** After `nix build`, `ls result` shows what was built. `ls result/` (with trailing slash) dereferences the symlink and shows its contents.

---

## Reference: Command quick-lookup

| Goal | Command |
|---|---|
| See what flake exposes | `nix flake show --no-update-lock-file` |
| Enter dev shell (run a command) | `nix develop --no-update-lock-file --command bash -c "<cmd>"` |
| Run default app | `nix run --no-update-lock-file` |
| Run named app | `nix run .#<name> --no-update-lock-file` |
| Build default package | `nix build --no-update-lock-file` |
| Build named package | `nix build .#<name> --no-update-lock-file` |
| Inspect lock file | `cat flake.lock` |
| Read flake inputs | `nix flake metadata --no-update-lock-file` |

All commands must be run from the directory containing `flake.nix`.
All commands must include `2>&1` at the end.