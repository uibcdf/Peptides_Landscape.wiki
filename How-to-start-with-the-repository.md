Cloning the repository:

```bash
gh repo clone uibcdf/Peptides_Landscape
```

Create the conda environment:

```bash
conda create -n Peptides_Landscape@uibcdf_3.11 python=3.11
```

Activate the conda environment:

```bash
conda activate Peptides_Landscape@uibcdf_3.11
```

Installing packages:

```bash
conda install mamba
mamba install openmm jupyter nglview mdtraj tqdm networkx matplotlib
```