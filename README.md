# NVTT3 PNG → DDS (BC7) Batch Compressor

A small Bash script that converts every PNG in a folder to a BC7-compressed DDS texture using NVIDIA's `nvcompress` command-line tool from NVIDIA Texture Tools 3 (NVTT3).

## What it does

1. Reads all `*.png` files from `./images`.
2. Creates `./dds_output` if it does not exist.
3. For each PNG, runs `nvcompress -bc7` and writes `<name>.dds` into `./dds_output`.
4. Prints a progress line per file and a completion message at the end.

Example:

```
./images/rock_albedo.png  →  ./dds_output/rock_albedo.dds
```

## Requirements

- Bash
- NVIDIA Texture Tools 3 with `nvcompress` available on your `PATH`
  (check with `which nvcompress`)

## Usage

Run the script from the directory that contains the `images/` folder, because the paths are relative:

```bash
cd /path/to/project
chmod +x compress_bc7.sh   # first run only
./compress_bc7.sh
```

Expected layout:

```
project/
├── compress_bc7.sh
├── images/
│   ├── rock_albedo.png
│   └── wood_albedo.png
└── dds_output/            # created automatically
    ├── rock_albedo.dds
    └── wood_albedo.dds
```

## Configuration

| Variable     | Default          | Purpose                          |
|--------------|------------------|----------------------------------|
| `INPUT_DIR`  | `./images`       | Folder containing source PNGs    |
| `OUTPUT_DIR` | `./dds_output`   | Folder for generated DDS files   |

To change either value, edit the variables at the top of the script.

The compression format is set by the `-bc7` flag on the `nvcompress` line. Other formats supported by `nvcompress` (for example `-bc1` or `-bc3`) can be substituted there if you want to compare compression tests.

## Notes and limitations

- Only files ending in `.png` (lowercase extension) are processed. `.PNG` files are skipped by the glob.
- Output names keep the source base name, so two inputs with the same base name in different subfolders would collide. The script does not scan subfolders.
- The script does not check whether `nvcompress` succeeded. A failed conversion is reported in the output, but processing continues with the next file, and the final "files compressed." message prints even if some conversions failed.
- If `./images` contains no PNGs, the loop does nothing and the script still reports completion.
- Existing `.dds` files in the output folder are overwritten.

## Possible improvements

- Add `set -euo pipefail` or check each `nvcompress` exit code to catch failures.
- Check that `INPUT_DIR` exists and that `nvcompress` is installed before starting.
- Accept the input and output directories and the BC format as command-line arguments.