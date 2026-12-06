# MuDD Dataset Access Guide

## Dataset Overview

The **MuDD (Multimodal Deception Detection) Dataset** is a multimodal dataset for deception detection research collected at the University of Electronic Science and Technology of China (UESTC). It is hosted on Hugging Face (**gated access, AES-256 encrypted `.7z` archives**) for approved academic research:

👉 **Hugging Face Dataset Repository**: https://huggingface.co/datasets/jackron/MuDD

### Dataset Statistics

- **Participants**: 130 (`S001`–`S130`, anonymized)
- **Total Recording Duration**: Approximately 690 minutes across all participants
- **Paradigm**: Guilty Knowledge Test (GKT) number-guessing game with truth/deception instructions
- **Data Modalities**:
  - 📹 **Video**: Aligned 224×224 facial frames (30 fps)
  - 🎵 **Audio**: Synchronized speech segments (48 kHz, 16-bit mono WAV)
  - 🧠 **Physiological Signals**: GSR, PPG, and HR (256 Hz Shimmer recordings)
  - 🧩 **Personality Traits**: Big-Five personality annotations (60-item BFI-2 responses and O/C/E/A/N domain scores)
- **Annotations & Benchmark Assets**: Clip-level binary truth/deception labels, trial-level 10-class hidden-number targets, official 5-fold cross-validation splits, and pre-extracted VideoMAEv2 (768-dim) and WavLM (1024-dim) features

---

## How to Apply for Dataset Access

### Step 1: Read the Data Use Agreement

Carefully read the [MuDD Data Use Agreement](MuDD_Data_Use_Agreement.docx) document. Key terms include:

✅ **Permitted Uses**:
- Academic and educational research
- Non-commercial scientific studies
- Method development and evaluation

❌ **Prohibited Uses**:
- Commercial products or services
- Operational decision-making about individuals
- Surveillance, screening, or law enforcement
- Redistribution to unauthorized parties

### Step 2: Complete the Application Form

The application form is included in the Data Use Agreement document. You need to provide:

**Section A: Applicant Information**
- Full name
- Email address
- Affiliation (university/research institution)
- Position (student, postdoc, faculty, etc.)
- ORCID or researcher ID (if available)
- Brief research description (1–2 paragraphs)

**Section B: Supervisor/PI Approval (for students)**
- Supervisor's name and email
- Supervisor's signature and date

### Step 3: Submit Your Application

1. **Email the signed application**:
   - **Email to**: `darcy981020@gmail.com` (or `liuyao@uestc.edu.cn`)
   - **Subject**: `MuDD Dataset Access Request - [Your Name]`
   - **Attach**: Completed and signed Data Use Agreement form (including the Supervisor/PI signature page for student applicants)
2. **Request access on Hugging Face**:
   - Submit an access request on the [Hugging Face MuDD dataset page](https://huggingface.co/datasets/jackron/MuDD) using the same institutional affiliation and email address.

### Step 4: Approval, Download & Decryption

- Applications are typically reviewed within 3–5 business days.
- Once approved, your Hugging Face download request will be granted and you will receive an email containing the `.7z` archive decryption password.
- Follow the SHA256 verification, decryption, and unpacking instructions on the [Hugging Face MuDD dataset page](https://huggingface.co/datasets/jackron/MuDD).
- To prepare the symlinked directory layout expected by the GPD training scripts, run `MuDD_v1.0/scripts/build_gpd_workspace.py` as described in the [main README](../README.md#-quick-start).

---

## Responsibilities After Access

### ✅ DO:
- Use the dataset only for your approved research purpose
- Store data securely with appropriate access controls
- Cite the official paper in any publications
- Report unauthorized access or data breaches immediately

### ❌ DON'T:
- Share access credentials, decryption passwords, or dataset files with others
- Upload raw data to public repositories
- Attempt to identify or contact participants
- Use the dataset for commercial purposes

---

## Citation Requirements

Any publication using MuDD **must cite**:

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

---

## Contact

For questions about dataset access:

- **Peiyuan Jiang**: darcy981020@gmail.com
- **Yao Liu** (Corresponding Author): liuyao@uestc.edu.cn
- **Affiliation**: University of Electronic Science and Technology of China (UESTC)

For code-related questions, please open an issue on [GitHub](https://github.com/PANPANKK/Deception-Detection/issues).

---

## Frequently Asked Questions

### Q1: Can I use MuDD for my company's research project?

**A**: MuDD is available only for non-commercial academic research. Commercial use requires separate authorization. Contact `darcy981020@gmail.com` or `liuyao@uestc.edu.cn` for dataset inquiries.

### Q2: Can I share the dataset with my collaborators?

**A**: Collaborators who need direct access must submit their own applications. You cannot share credentials, decryption passwords, or dataset files.

### Q3: Can I publish sample images or audio clips from MuDD?

**A**: Raw or identifiable participant-level data (facial images, audio clips, or physiological recordings) cannot be publicly released without prior written permission. You may publish aggregate statistics, evaluation results, and non-identifiable research artifacts.

### Q4: What if I'm a student? Do I need my supervisor's approval?

**A**: Yes, student applicants must obtain their supervisor's or principal investigator's (PI) review and signature on the application form.

### Q5: How long does dataset access last?

**A**: Access is typically granted for the duration of your approved research project. If your project extends beyond the initial timeframe, you may need to renew your application.

### Q6: What happens if I violate the agreement?

**A**: Violations may result in immediate termination of access and a requirement to delete all dataset copies. Serious violations may be reported to your institution.

### Q7: Can I use MuDD to train commercial models?

**A**: No. Training or validating models for commercial deployment is not permitted under the current agreement.
