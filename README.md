# AIMD trajectories of CoN4 and CoN4Cl in water

Two ab initio molecular dynamics trajectories from VASP. In both, a CoN4 site in a 42-carbon sheet is in contact with 59 water molecules. The two systems differ by one Cl atom.

| System | Composition | Atoms | Parts | MD steps | Simulated time |
|---|---|---|---|---|---|
| `CoN4Cl/` | C42 N4 Co Cl + 59 H2O | 225 | 4 | 22,000 | 11.00 ps |
| `CoN4/` | C42 N4 Co + 59 H2O | 224 | 5 | 22,000 | 11.00 ps |

Each system's trajectory was run as consecutive parts, and each part was a separate VASP run. Every part is stored as its own `XDATCAR`, compressed with xz. The parts are numbered in run order, and every MD step is written.

Both trajectories are given up to 11.00 ps, so the last part of each holds only the first steps of its run. Every other part is the complete, unmodified `XDATCAR` of its run.

## Parts

### CoN4Cl

| File | Steps | Time (ps) |
|---|---|---|
| `XDATCAR_part1.xz` | 2,000 | 0.00 – 1.00 |
| `XDATCAR_part2.xz` | 8,540 | 1.00 – 5.27 |
| `XDATCAR_part3.xz` | 6,620 | 5.27 – 8.58 |
| `XDATCAR_part4.xz` | 4,840 | 8.58 – 11.00 |

### CoN4

| File | Steps | Time (ps) |
|---|---|---|
| `XDATCAR_part1.xz` | 2,000 | 0.00 – 1.00 |
| `XDATCAR_part2.xz` | 7,229 | 1.00 – 4.61 |
| `XDATCAR_part3.xz` | 7,692 | 4.61 – 8.46 |
| `XDATCAR_part4.xz` | 3,904 | 8.46 – 10.41 |
| `XDATCAR_part5.xz` | 1,175 | 10.41 – 11.00 |

### How the parts connect

Part 1 runs with every atom free.

From part 2 onward, the C, N, Co and Cl atoms are held fixed by selective dynamics, and only the water moves.

Part 2 starts from the final positions of part 1, with new velocities drawn at 300 K. Its first frame therefore repeats the last frame of part 1.

Each later part continues from the previous part's final positions and velocities (its CONTCAR), so there is no repeated frame between those parts.

## Reading the files

ASE reads the compressed files directly:

```python
from ase.io import read

frames = []
for k in range(1, 5):  # use range(1, 6) for CoN4
    part = read(f"CoN4Cl/XDATCAR_part{k}.xz", index=":")
    frames += part[1:] if k == 2 else part  # drop the frame that part 2 repeats
print(len(frames))
```

To get the plain `XDATCAR` files, decompress with `xz -dk XDATCAR_part1.xz`, or with 7-Zip on Windows.
