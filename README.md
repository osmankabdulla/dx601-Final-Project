# Exploratory Iris Analysis and Principal Components

Correlation, numeric-target regression, PCA and outlier detection on Iris.

## Approach
- Analyzed distributions and pairwise relationships.
- Compared full-feature and single-feature linear regression.
- Used PCA to visualize variance and outliers.

## Recorded results
- Recorded petal-width correlation with numeric target 0.9565; first retained components explained 97.76% of variance.

## Limitations
Regression on a numeric species encoding is a mathematical exercise, not classifier accuracy.

## Files and reproduction
- [.gitignore](.gitignore)
- [README.md](README.md)
- [project.ipynb](project.ipynb)
- [requirements.txt](requirements.txt)

Install dependencies into an isolated Python environment:

    python -m pip install -r requirements.txt
    python -m pip install jupyterlab
    jupyter lab


Public PMLB Iris dataset, downloaded by notebook.

## Provenance and disclosure
Boston University M.S. Data Science coursework. Portfolio presentation reorganized with AI assistance; original implementation and recorded analysis retained where available. Notebook-specific AI-use acknowledgments are preserved where present. Results checked against saved artifacts; notebooks not rerun end-to-end. Confirm sharing rights for coursework, course starter code, team work, and data before public distribution.

### Original course references

- https://github.com/bu-cds-omds/dx500-examples
- https://github.com/bu-cds-omds/dx601-examples
- https://github.com/bu-cds-omds/dx602-examples
