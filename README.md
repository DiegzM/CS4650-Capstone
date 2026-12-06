# CS4650-Capstone
CS4650 Capstone Project

How to set up the environment and run the project:

1. Create the conda environment and activate it:
```bash
conda env create -f environment.yml
conda activate CS4650-Capstone
```

2. If using Jupyter: Install ipykernel so classic Jupyter notebooks can use the created environment:
```bash
python -m ipykernel install --user --name=CS4650-Capstone
```

3. Navigate to the ipynb file you want to run and open it with
- If using VSCode, go to the topright, click on "Select Kernel", and choose "CS4650-Capstone" from the list.
- If using classic Jupyter Notebook, go to "Kernel" -> "Change kernel" and select "CS4650-Capstone".

4. Run the notebook cells as usual.