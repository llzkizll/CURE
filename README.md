<h1 align="center">
  <img src="./assets/cure-planet.gif" width="900" alt="CURE by ZKIZ">
</h1>

<p align="center">A Windows command-line toolkit for working with local Python scripts and building executables.</p>

<p align="center">
  <a href="https://github.com/llzkizll"><img src="./assets/github.png" height="34" alt="ZKIZ on GitHub"></a>
  &nbsp;
  <img src="./assets/windows.png" height="34" alt="Windows">
</p>

<table align="center">
  <thead>
    <tr><th align="center">Example</th></tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">
        <a href="./assets/cure-example.png"><img src="./assets/cure-example.png" width="420" alt="CURE terminal screenshot with its blue pixel-art logo"></a>
      </td>
    </tr>
  </tbody>
</table>

## Local Python tools

| Tool | Input | Output |
| --- | --- | --- |
| **Python obfuscation** | `script.py` | `protected_script.py` next to the input file |
| **Python to EXE** | `script.py` | `dist/script.exe` in the current working directory |

### Python obfuscation

This tool creates a Python wrapper around compiled bytecode. Run the generated file with the same Python major and minor version used to create it. [Python bytecode compatibility](https://docs.python.org/3/library/marshal.html)

### Python to EXE

This tool uses PyInstaller to bundle the script with the Python interpreter and detected dependencies in a single Windows executable. Install your input script's dependencies in the build environment before packaging it. [PyInstaller documentation](https://pyinstaller.org/en/stable/)

<p align="center">
  <img src="./assets/orbite.gif" width="900" alt="">
</p>
