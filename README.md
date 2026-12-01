# TabPFN Inductive Bias Explorer

**Live site: https://nhandoan1203.github.io/tabpfn-explorer/explorer/**

Interactive D3 pages for the NYU DS-GA 3001 project *What Has TabPFN's Prior Learned?* by Kiet Nguyen and Nhan Doan:

- **Overview**: the six frozen hypotheses and all 16 tests, as confidence intervals against their margins.
- **Synthetic**: compare any two of nine models (TabPFN v2 and 3.5, GP, SVM, logistic regression, MLP, k-NN, random forest, gradient boosting) on eight 2D datasets, grow the context size, and browse the bias map.
- **Real data**: the 33-dataset tree-vs-smooth screen and per-prediction comparisons on the 8 studied OpenML datasets.
- **Boundary explorer** (site root): the original side-by-side surface viewer.

This is a published copy of the `interface/` folder of the project repository,
[KNguyen37/tabpfn-inductive-bias](https://github.com/KNguyen37/tabpfn-inductive-bias), where the code, data pipeline and results live.
To rebuild its data, run `scripts/export_interface.py` and `scripts/export_explorer.py` there.
