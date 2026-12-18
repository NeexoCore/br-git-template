# B&R Automation Studio Git Template

Clean, production-ready `.gitignore` and `.gitattributes` files for B&R Automation Studio 4 and 6 projects, including mapp technologies and Safety.

## Quick start

1. Copy `.gitignore` and `.gitattributes` into the same directory as your `.apj` file. If the Automation Studio project lives inside a subfolder of your repository, adjust the leading `/` paths in `.gitignore` to match.
2. If you are adding `.gitattributes` to an existing repository, renormalize tracked files once and commit the change:
   ```bash
   git add --renormalize .
   git commit -m "Apply Automation Studio .gitattributes"
   ```
3. In Automation Studio, open **Project -> Settings** and disable **Save Automation Runtime support files to project**. This keeps runtime binaries out of `/AS/System/` and prevents repository bloat.

## Supported versions and technologies

- **Automation Studio:** 4.x and 6.x (including AS 6.9)
- **Automation Studio Code:** VS Code extensions (AS 6.9+) and standalone Eclipse Theia (earlier AS 6.x)
- **mapp & platform:** mapp View, mapp Motion, mapp Services, mapp Vision, OPC UA, DTM, ARsim, and ST/C/C++ libraries
- **Safety:** Legacy Safety, mapp Safety (SafeDESIGNER), and Safety+ (SafeDesigner+ / SafeLOGIC-X)

## Safety workflow

### Legacy Safety and mapp Safety (SafeDESIGNER)

- **Track the full Safety project by default:** Keep `DLFiles`, `src.st1`, `tmp.sto`, all POU folders, and all `.set` files (`cpu.set`, `task.set`) under version control so a fresh clone builds and transfers without requiring a manual SafeDESIGNER rebuild.
- **No merging:** Safety project files are binary and cannot be merged. Coordinate work so only one engineer edits Safety at a time.
- **Avoid accidental diffs:** SafeDESIGNER can touch files simply by opening a project. Discard unintended changes before committing.
- **Optional `C/PLC/R/CPU` exclusion:** If you want to exclude compile-time debug artifacts inside `C/PLC/R/CPU` while keeping required files (`.xml`, `src.st1`, `tmp.sto`, `.set`), uncomment the optional block in `.gitignore`.

### Safety+ / SafeDesigner+ (AS 6 / SafeLOGIC-X)

- Generated artifacts and local workspace folders (`src-gen/`, `.artifactidentity/src-gen.json`, `oem-data/`, `.shadowcopy/`, `target/`, `.log/`, `libspecs/`, `.cproject`) are ignored automatically.
- Because `/Temp/SafetyPlus/` is local to each workstation, run one local build after `git clone` before starting online monitoring.

## Key rules and common pitfalls

- **`* -text` in `.gitattributes`:** Preserves original CRLF line endings across Automation Studio files and prevents Git line-ending conversion from corrupting DTM, firmware, and Safety binaries.
- **`-merge` on `*.uad` and `*.mpalarmxcore`:** Prevents Git from auto-merging XML configuration files into invalid states. Conflicting changes are flagged for explicit resolution instead.
- **`*.ext binary`:** Treats `.ext` files strictly as binary.
- **Never ignore `*.a` or `*.br` globally:** Binary libraries under `Logical/Libraries/*/SG4/` must remain tracked, otherwise rebuilds can finish without generating transfer files.
- **Never ignore `*.set` globally:** Keeping `/*.set` rooted to the project root ignores local user settings while preserving `cpu.set` and `task.set` inside Safety folders.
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
