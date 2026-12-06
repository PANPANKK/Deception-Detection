# GPD: Physiological Signal-Guided Progressive Cross-Modal Distillation for Non-Contact Deception Detection

**Official PyTorch implementation of MM'26 paper**

[![Paper](https://img.shields.io/badge/Paper-MM'26-blue)](docs/GPD_MM26_Paper.pdf)
[![Dataset](https://img.shields.io/badge/Dataset-MuDD%20on%20Hugging%20Face-FFD21E?logo=huggingface&logoColor=black)](https://huggingface.co/datasets/jackron/MuDD)
[![License](https://img.shields.io/badge/License-MIT-yellow)](LICENSE)

---

## 📖 Overview

This repository contains the official implementation of our MM'26 paper: **"GPD: Physiological Signal-Guided Progressive Cross-Modal Distillation for Non-Contact Deception Detection"**.

### Key Contributions

- **MuDD Dataset**: A new **M**ultimodal **D**eception **D**etection dataset collected from 130 participants performing a number-guessing game, with synchronized video, audio, and physiological signals (GSR, PPG, HR), and Big-Five personality annotations (six modalities in total).
- **GPD Framework**: A progressive cross-modal knowledge distillation method that transfers knowledge from contact-based physiological sensors to non-contact audio-visual modalities.
- **State-of-the-art Performance**: Achieves superior deception detection using only video or audio, without requiring physiological sensors at inference time.

---

## 🗂️ Table of Contents

- [Installation](#-installation)
- [Dataset Access](#-dataset-access)
- [Quick Start](#-quick-start)
- [Training](#-training)
- [Evaluation](#-evaluation)
- [Citation](#-citation)
- [License](#-license)
- [Contact](#-contact)

---

## 🔧 Installation

### Requirements

- Python 3.9+
- PyTorch 2.0+
- CUDA-enabled GPU (recommended)

The supplied `.sh` commands require Bash (Linux, macOS, WSL, or Git Bash). In Windows PowerShell, use the Python command below and pass paths explicitly.

### Setup

1. Clone this repository:

```bash
git clone https://github.com/PANPANKK/Deception-Detection.git
cd Deception-Detection
```

2. Unpack the bundled GSR teacher source code and 5-fold checkpoints (`GPD_teacher_source_and_weights.zip`):

```bash
unzip GPD_teacher_source_and_weights.zip
mv GPD/gsr_time2graphplus GPD/teacher_checkpoints GPD/README_TEACHER.md .
rmdir GPD
```

*(Optional)* Verify teacher checkpoint checksums from the repository root:

```bash
sha256sum -c teacher_checkpoints/SHA256SUMS
```

3. Install student and teacher dependencies:

```bash
pip install -r requirements.txt
pip install -r gsr_time2graphplus/requirements.txt
```

---

## 🗄️ Dataset Access

The **MuDD (Multimodal Deception Detection) Dataset** is hosted on Hugging Face (**gated access, AES-256 encrypted archives**) and is available for academic research purposes only:

👉 **Hugging Face Dataset Repository**: https://huggingface.co/datasets/jackron/MuDD

### Dataset Overview

- **130 participants** (`S001`–`S130`, anonymized)
- **Approximately 690 minutes in total** under the Guilty Knowledge Test (GKT) number-guessing game paradigm
- **Six synchronized modalities**:
  - 📹 Video (aligned 224×224 facial frames, 30 fps)
  - 🎵 Audio (48 kHz mono WAV speech segments)
  - 🧠 Physiological signals: GSR, PPG, HR (256 Hz Shimmer recordings)
  - 🧩 Personality traits: Big-Five (60-item BFI-2 + O/C/E/A/N domain scores)
- **Ground-truth annotations & benchmark assets**: Clip-level binary truth/deception labels, trial-level 10-class hidden-number labels, official 5-fold cross-validation splits, and pre-extracted VideoMAEv2 / WavLM features

### How to Access

1. **Read the Data Use Agreement**: [MuDD_Data_Use_Agreement.docx](docs/MuDD_Data_Use_Agreement.docx)
2. **Complete the Application Form**: Download and fill out the form in the agreement document (student applicants must obtain supervisor/PI signature)
3. **Submit your application**:
   - Email the signed form to **darcy981020@gmail.com** (or **liuyao@uestc.edu.cn**) with subject `MuDD Dataset Access Request - [Your Name]`
   - Submit an access request on the [Hugging Face MuDD dataset page](https://huggingface.co/datasets/jackron/MuDD)
4. **Download & Decrypt**: Once approved, you will receive Hugging Face download access and the `.7z` archive decryption password via email. See the Hugging Face dataset page for SHA256 verification, decryption, and unpacking instructions.

### Terms of Use

- ✅ Academic and non-commercial research only
- ❌ No commercial use or operational deployment
- ❌ No redistribution or sharing with unauthorized parties
- ✅ Must cite our paper in any publications using MuDD

For full terms, see [MuDD_Data_Use_Agreement.docx](docs/MuDD_Data_Use_Agreement.docx) and [docs/DATASET_ACCESS_GUIDE.md](docs/DATASET_ACCESS_GUIDE.md).

---

## 🚀 Quick Start

### 1. Prepare Workspace from MuDD v1.0

Raw video/audio files are not passed directly to the student training scripts. After downloading, decrypting, and unpacking `MuDD_v1.0/` from https://huggingface.co/datasets/jackron/MuDD, run the bundled helper script to generate the exact directory layout (`video_data/`, `audio_data/`, and `splits/5fold/`) via symlinks without duplicating files:

```bash
python MuDD_v1.0/scripts/build_gpd_workspace.py \
  --mudd_root /path/to/MuDD_v1.0 \
  --out_dir /path/to/gpd_workspace
```

The resulting layout expected by the scripts is:

```text
data/<subject_id>/features/<session>/Q03.{pt,npy} ... Q22.{pt,npy}
data/<subject_id>/dataset/<session>/Event_001.csv ... Event_022.csv
data/<subject_id>/dataset/<session>/label.csv
splits/fold_1/train_ids.txt
splits/fold_1/test_ids.txt
... through fold_5
teacher_checkpoints/fold_1/best_ckpt.pt
... through fold_5
```

`label.csv` requires `question_id,label` columns (`0` = truth, `1` = lie), with `Q03`–`Q22` containing exactly two lie questions corresponding to the same hidden number. Split text files contain one subject ID per line with disjoint train/test sets. Feature formats supported: `.pt`, `.pth`, `.npy`, `.npz`.

### 2. Set Environment Variables

Before running the Bash experiment wrappers, export the required paths:

```bash
# Teacher code & checkpoints (from unzipped GPD_teacher_source_and_weights.zip)
export VIDEO_TEACHER_REPO_ROOT="$PWD/gsr_time2graphplus"
export VIDEO_TEACHER_CKPT_ROOT="$PWD/teacher_checkpoints"
export AUDIO_TEACHER_REPO_ROOT="$PWD/gsr_time2graphplus"
export AUDIO_TEACHER_CKPT_ROOT="$PWD/teacher_checkpoints"

# Student data & 5-fold splits (from build_gpd_workspace.py)
export VIDEO_DATA_ROOT=/path/to/gpd_workspace/video_data
export VIDEO_SPLIT_ROOT=/path/to/gpd_workspace/splits/5fold
export AUDIO_DATA_ROOT=/path/to/gpd_workspace/audio_data
export AUDIO_SPLIT_ROOT=/path/to/gpd_workspace/splits/5fold
```

### 3. Run Pre-configured Experiments

The scripts below run 5-fold cross-validation with Adam, 120 epochs, batch size 16, learning rate / weight decay `1e-4`, hidden / re-embedding dimensions `512` / `256`, dropout `0.3`, digit KD weight `0.7`, feature KD weight `0.2`, and temperature `2.0` (paper Section 5.1):

```bash
# Train video-based student model
bash commands/run_video_best.sh /path/to/output_root

# Train audio-based student model
bash commands/run_audio_best.sh /path/to/output_root

# Run both sequentially
bash commands/run_all.sh /path/to/output_root
```

---

## 🏋️ Training

### Direct Python Usage

```bash
python code/train_video_genlie_q2d_progressive_kd_5fold.py \
  --data_root /path/to/gpd_workspace/video_data \
  --split_root /path/to/gpd_workspace/splits/5fold \
  --teacher_repo_root ./gsr_time2graphplus \
  --teacher_ckpt_root ./teacher_checkpoints \
  --student_modality video \
  --out_dir /path/to/output \
  --select_on test \
  --lambda_digit_kd 0.7 --lambda_feat_align 0.2 --temp_digit 2.0 \
  --epochs 120 --batch_size 16
```

For Windows PowerShell, use a single line (Bash `\` line continuation and `export` do not work in PowerShell):

```powershell
python code/train_video_genlie_q2d_progressive_kd_5fold.py --data_root "F:/path/to/video_data" --split_root "F:/path/to/splits/5fold" --teacher_repo_root "./gsr_time2graphplus" --teacher_ckpt_root "./teacher_checkpoints" --student_modality video --out_dir "F:/path/to/output" --select_on test --epochs 120 --batch_size 16
```

### Repeated Multi-Seed Runs

To repeat the 5-fold experiment across multiple random seeds (passing `SEED` to the wrapper scripts):

```bash
for s in 42 43 44 45 46; do
  SEED=$s OUT_DIR=/path/to/output_root/video_seed_${s} bash commands/run_video_best.sh /path/to/output_root
  SEED=$s OUT_DIR=/path/to/output_root/audio_seed_${s} bash commands/run_audio_best.sh /path/to/output_root
done
```

### Preprocessing Notes

- **GSR (Teacher)**: 2 Hz low-pass filter, downsampled from 256 Hz to 32 Hz, fixed 14-second segments (448 sampling points). The frozen `Time2GraphPlusForGSR` teacher outputs 80-dimensional penultimate embeddings. See `README_TEACHER.md` (inside `GPD_teacher_source_and_weights.zip`) for teacher training and inference commands.
- **Visual (Student)**: Face detection & alignment followed by VideoMAEv2 feature extraction (768-dimensional embeddings).
- **Audio (Student)**: Pretrained WavLM acoustic embeddings aligned to question segment boundaries (the pre-extracted `.npy` features released in MuDD v1.0 are 1024-dimensional and automatically detected by the dataloader).

### Key Arguments

- `--student_modality`: Choose `video` or `audio` as the non-contact student modality
- `--out_dir`: Output directory
- `--teacher_repo_root`, `--teacher_ckpt_root`: Paths to `gsr_time2graphplus/` and `teacher_checkpoints/`
- `--lambda_rank_kd`, `--lambda_digit_kd`, `--lambda_feat_align`: Distillation loss weights (defaults: `0.0`, `0.7`, `0.2`)
- `--temp_rank`, `--temp_digit`: Distillation temperatures (defaults: `2.0`)
- `--progressive_mode`, `--stage1_epochs`, `--stage2_epochs`: Progressive weighting schedule
- `--select_on`: `test` (default, matching the paper's evaluation setup) or `val` (enables an inner validation split via `--val_ratio`, default `0.2`)

For full hyperparameter settings, refer to `commands/run_video_best.sh` and `commands/run_audio_best.sh`, or run:

```bash
python code/train_video_genlie_q2d_progressive_kd_5fold.py --help
```

---

## 📊 Evaluation

After training, the script automatically evaluates on the 5-fold test splits and writes:

- `summary.json`: Overall Top-1/Top-2/Top-3 and sample-weighted fold-average F1/AUC (plus pooled binary diagnostics)
- `fold_metrics.csv`: Per-fold performance and routing statistics
- `detail_predictions.csv`: Subject-level hidden-digit predictions
- `detail_question_binary.csv`: Question-level binary predictions
- `model_complexity.{csv,json}`: Parameter count and FLOPs per sample
- `fold_1/best_student.pt` – `fold_5/best_student.pt`: Best student checkpoints (including normalization statistics)

### Non-Distilled Baseline Script

`code/eval_video_genlie_5fold.py` trains and evaluates the standalone non-distilled GENLIE student baseline (it does not load `best_student.pt` from KD runs):

```bash
python code/eval_video_genlie_5fold.py \
  --data_root /path/to/gpd_workspace/video_data \
  --split_root /path/to/gpd_workspace/splits/5fold \
  --out_dir /path/to/baseline_output \
  --feature_modality video --epochs 120 --batch_size 16
```

---

## 📝 Citation

If you use the MuDD dataset or GPD code in your research, please cite:

```bibtex
@inproceedings{jiang2026gpd,
  title={GPD: Physiological Signal-Guided Progressive Cross-Modal Distillation for Non-Contact Deception Detection},
  author={Jiang, Peiyuan and Liu, Yao and Gan, Yanglei and Yang, Jiaye and Ahmad, Khwaja Mutahir and Liao, Zhenlong and Liu, Lu and Peng, Xuefeng and Xue, Yuewei and Yao, Daibing and Liu, Qiao},
  booktitle={Proceedings of the 34th ACM International Conference on Multimedia},
  year={2026},
  organization={ACM},
  doi={10.1145/3767308.3835225}
}
```

The paper badge at the top opens the [local paper copy](docs/GPD_MM26_Paper.pdf).

---

## 📄 License

This code repository is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

**Note**: The MuDD dataset is governed separately by the [Data Use Agreement](docs/MuDD_Data_Use_Agreement.docx) and is available only for approved academic research.

---

## 👥 Contact

For questions about the code or dataset access:

- **Peiyuan Jiang**: darcy981020@gmail.com
- **Yao Liu** (Corresponding Author): liuyao@uestc.edu.cn

**Affiliation**: University of Electronic Science and Technology of China (UESTC)

---

## 📌 Repository Structure

```text
Deception-Detection/
├── README.md                              # This file
├── LICENSE                                # MIT License
├── requirements.txt                       # Student Python dependencies
├── GPD_teacher_source_and_weights.zip     # Frozen GSR teacher source (gsr_time2graphplus) & 5-fold checkpoints
├── docs/
│   ├── MuDD_Data_Use_Agreement.docx       # Dataset access agreement & application form
│   ├── GPD_MM26_Paper.pdf                 # Local paper copy
│   └── DATASET_ACCESS_GUIDE.md            # Dataset application guide
├── code/
│   ├── train_video_genlie_q2d_progressive_kd_5fold.py  # Main GPD progressive KD training & evaluation script
│   └── eval_video_genlie_5fold.py                      # Non-distilled GENLIE baseline & shared utilities
└── commands/
    ├── run_video_best.sh                  # Video student experiment wrapper
    ├── run_audio_best.sh                  # Audio student experiment wrapper
    └── run_all.sh                         # Run both modalities sequentially
```

---

**⭐ If you find this work useful, please star the repository!**
