## How to run and test commands


<details>
  <summary>Test Version</summary>

### Step 1: Compiling

```bash
cargo build --release
```
### Step 2: Path
To simplify access, add the folder to your PATH (Adapt to your needs)

```bash
echo 'export PATH="$HOME/chemin-du-dossier/target/release:$PATH"' >> ~/.bashrc
source ~/.bashrc
```
This command adds the line to the end of your `~/.bashrc` file, so each time you open a terminal the folder containing `guts` will be in the PATH.
`source ~/.bashrc` reloads the config immediately in the current session.

---
### Step 3: Test it !
You can check this with `cargo test` or simply test cmd in your terminal.

After that, you can simply type :
```bash
guts help
guts init
guts hash-object README.md
guts cat-file
```
</details>

---

<details>
  <summary>Windows Installer</summary>

### If you are using `our Windows installer`, simply follow the steps after installing our `Guts_Installer.exe`.

</details>


