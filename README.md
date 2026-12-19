# B&R Automation Studio Git Template

Clean, practical baseline `.gitignore` and `.gitattributes` files for B&R Automation Studio 4 and 6 projects, including mapp technologies and Safety.

## Quick start

1. Copy `.gitignore` and `.gitattributes` into the same directory as your `.apj` file. If the Automation Studio project lives inside a subfolder of your repository, adjust the leading `/` paths in `.gitignore` to match.
2. If you are adding `.gitattributes` to an existing repository, renormalize tracked files once and commit the change:
   ```bash
   git add --renormalize .
   git commit -m "Apply Automation Studio .gitattributes"
   ```

## Covered versions and technologies

- **Automation Studio:** 4.x and 6.x
- **Editor metadata:** `.vscode/` and `.theia/` folders from Automation Studio Code setups in AS 6.x
- **mapp & platform:** mapp View, mapp Motion, mapp Services, mapp Vision, OPC UA, DTM, ARsim, and ST/C/C++ libraries
- **Safety:** Legacy Safety, mapp Safety (SafeDESIGNER), and Safety+ (SafeDesigner+ / SafeLOGIC-X)

## Safety workflow

### Legacy Safety and mapp Safety (SafeDESIGNER)

- **Track the full Safety project by default:** Keep `DLFiles`, `src.st1`, `tmp.sto`, all POU folders, and all `.set` files (`cpu.set`, `task.set`) under version control so a fresh clone builds and transfers without requiring a manual SafeDESIGNER rebuild.
- **No merging:** Safety project files are binary and cannot be merged. Coordinate work so only one engineer edits Safety at a time.
- **Avoid accidental diffs:** In practice, SafeDESIGNER may modify files simply when opening a project. Review `git status` and discard unintended diffs before committing.
- **Optional `C/PLC/R/CPU` exclusion:** The `.gitignore` contains a commented-out block that excludes files in `C/PLC/R/CPU` except selected file types. It is disabled by default; test it on your own project before enabling it.

### Safety+ / SafeDesigner+ (AS 6 / SafeLOGIC-X)

- Generated artifacts and local workspace folders (`src-gen/`, `.artifactidentity/src-gen.json`, `oem-data/`, `.shadowcopy/`, `target/`, `.log/`, `libspecs/`, `.cproject`) are ignored by this `.gitignore`. The rules are scoped to `/Physical/`, so folders with the same names elsewhere, such as `Logical/target/`, stay tracked.
- Because `/Temp/` is not tracked in Git, run a local build after `git clone` before going online with Safety+.

## Key rules and common pitfalls

- **`* -text` in `.gitattributes`:** Preserves original line endings across Automation Studio files and avoids Git line-ending conversion issues on binary and configuration files.
- **`-merge` on `*.uad` and `*.mpalarmxcore`:** Forces Git to stop for explicit manual resolution whenever both branches modify these XML configuration files, avoiding unsafe auto-merges.
- **Never ignore `*.a` or `*.br` globally:** Binary libraries under `Logical/Libraries/*/SG4/` must remain tracked, otherwise clean clones can fail to build or produce incomplete build output.
- **Never ignore `*.set` globally:** Rooting `/*.set` to the project root ignores local user settings while avoiding accidental exclusion of `cpu.set` and `task.set` inside Safety folders.
- **No global `*.zip` rule:** Avoids unintentionally excluding packaged project assets or Safety+ artifacts.

## Verification checklist

Before adopting the template as your team standard, run through these checks on a real AS 4 and AS 6 project:

1. Clone the repository into a clean folder on a second workstation or workspace.
2. Open the project in Automation Studio and run **Rebuild All**.
3. Confirm transfer files are generated and ARsim starts without missing library or binary errors.
4. Open and compile the Safety project (SafeDESIGNER or SafeDesigner+) and verify transfer and online monitoring after a local build.
5. Run `git status` after opening, building, and closing Automation Studio to confirm no untracked build, temp, or editor files appear.
6. Test a branch merge where both branches modify a `.uad` or `.mpalarmxcore` file to confirm Git reports a conflict instead of silently auto-merging.

---

Maintained by [neexo ApS](https://www.neexo.dk/en).

We develop PLC and motion control software in B&R Automation Studio. With virtual commissioning, we can test the code before the machine is built.

[Explore our B&R engineering services →](https://www.neexo.dk/en/br-automation-studio)
