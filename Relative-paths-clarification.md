Some paths are treated differently when aren't set to absolute:  

| Path  | Relative to |
| ------------- | ------------- |
| `mods_dir` and `temp_dir`  | Current working directory.  |
| `template_dir`  | Directory with vmb.exe.  |
| `.vmbrc` folder  | Current working directory but defaults to the directory with vmb.exe when not overwritten by the `--rc` parameter. |
| Path to .cfg file (`--cfg`) | Each mod's directory.  |
| Paths in .cfg files | Each mod's directory for vmb, but for uploader it is relative to the directory with the .cfg file. |

You can use `--cwd` flag to force all paths which are relative to the executable's directory to be relative to the current working directory instead. You only need to use this flag if you're running vmb from the source code (via node.exe).