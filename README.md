# TabPFN Inductive Bias Explorer

**Live site: https://nhandoan1203.github.io/tabpfn-explorer/explorer/**

Interactive D3 pages for the NYU DS-GA 3001 project *What Has TabPFN's Prior Learned?* by Kiet Nguyen and Nhan Doan:

- **Overview**: four entry points and the six predictions we wrote down before seeing TabPFN's results, each with a *Show me* link to the view that proves or disproves it.
- **Synthetic**: compare any two of nine models (TabPFN v2 and 3.5, GP, SVM, logistic regression, MLP, k-NN, random forest, gradient boosting) on eight 2D datasets; press Grow n to watch the boundaries change smoothly as training points are added; click any spot to ask all nine models about it; switch to see how sharpness and direction are measured; and see which classic model TabPFN acts like at each spot.
- **Real data**: on 8 OpenML tables (10 seeds, 3,000 held-out rows each), which classic model TabPFN acts like, whether its confidence can be trusted, and who is right when it disagrees with another model; plus the 33-table screen of which tables favour trees or smooth models.
- **Boundary explorer** (site root): the original side-by-side surface viewer.

This is a published copy of the `interface/` folder of the project repository,
[KNguyen37/tabpfn-inductive-bias](https://github.com/KNguyen37/tabpfn-inductive-bias), where the code, data pipeline and results live.
To rebuild its data, run `scripts/export_interface.py`, `scripts/export_explorer.py` and `scripts/export_real_insights.py` there.
