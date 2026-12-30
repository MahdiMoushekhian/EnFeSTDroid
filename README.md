# EnFeSTDroid
Ensembled feature selection techniques based  Android malware detection

---

## 📄 Paper Implementation
This repository provides an **independent implementation** of the paper:

**[EnFeSTDroid]**  
Published in *Computers & Electrical Engineering, Elsevier, 2025*  
DOI: [https://doi.org/10.1016/j.compeleceng.2025.110763](https://doi.org/10.1016/j.compeleceng.2025.110763)

⚠️ **Note**: I am **not an author** of this paper. This repository is a community-driven implementation intended for learning, reproducibility, and experimentation.

---

## 🚀 Overview
- Implements the methodology described in the paper.  
- Provides scripts for **data preprocessing, training, evaluation, and visualization**.  
- Designed to be **modular and reproducible** for research and teaching purposes.  

---
## 🚧 Development Status
The modular `src/` implementation is currently under development. 
For a more accurate and detailed review, please use the notebooks 
in the `notebooks/` folder instead:
- **EnFeSTDroid.ipynb** — main version of the paper's implementation.
- **EnFeSTDroid_CV.ipynb** — cross-validation version of the paper.

---

## 📂 Structure
```
├── src/                 # Core implementation
│   ├── models/          # Model definitions
│   ├── utils/           # Helper functions
│   └── train.py         # Training script
├── data/                # Dataset (or instructions to download)
├── results/             # Experimental outputs
├── notebooks/           # Jupyter notebooks for analysis
├── requirements.txt     # Dependencies
└── README.md            # Documentation
```

---

## ⚙️ Installation
To set up the project locally, run:

```bash
git clone https://github.com/MahdiMoushekhian/EnFeSTDroid.git
cd EnFeSTDroid
pip install -r requirements.txt
```

---

## 📊 Usage

### 🔹 Training
Run the training script with the desired configuration file:

```bash
python src/train.py --config configs/experiment.yaml
```

### 🔹 Evaluation
Evaluate the trained model using the saved checkpoint:

```bash
python src/evaluate.py --model checkpoints/best_model.pth
```

---

### Visualize
Open the Jupyter notebooks in `notebooks/` for plots and analysis:
- `EnFeSTDroid.ipynb` — main version
- `EnFeSTDroid_CV.ipynb` — cross-validation version of the paper

---

## 📈 Results
- Reproduced results are consistent with the findings reported in the paper.  
- Metrics and plots are available in the `results/` folder.  

---

## 📚 Citation
If you use this repository, please cite the original paper:

```
@article{Author2025,
  title   = {EnFeSTDroid},
  author  = {Suruchi Jain, Hemant Goyal, Anshul Arora, Dhirendra Kumar},
  journal = {Computers & Electrical Engineering},
  year    = {2025},
  doi     = {https://doi.org/10.1016/j.compeleceng.2025.110763}
}
```

---

## 🤝 Contributing
Contributions are welcome! Please open an issue or submit a pull request.

---

## 📜 License
This project is released under the MIT License.

