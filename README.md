<a href="https://bhawna-sharma.vercel.app"><img src="assets/banner.svg" alt="Bhawna Sharma. I train models that read brain scans, faces, leaves, X-rays and music." width="100%"></a>

<p align="center">
  <a href="https://bhawna-sharma.vercel.app"><b>Portfolio with live demos</b></a> &nbsp;·&nbsp;
  <a href="https://huggingface.co/spaces/Bhawnasharma27/Music-Genre-Classifier"><b>Try my music classifier</b></a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/bhawnasharma27">LinkedIn</a> &nbsp;·&nbsp;
  <a href="mailto:bhawna.sharma.main@gmail.com">Email</a>
</p>

I study Data Science and Applications at **IIT Madras** (class of 2027). I'm a **computer vision research intern at Himachal Pradesh University**, where I study racial bias in face recognition.

| Top 100 | 6th of 866 | 99.27% | Selected |
|:--:|:--:|:--:|:--:|
| teams, Amazon ML Challenge | Kaggle Plant Leaf Super-Resolution | accuracy, brain tumour MRI, split by patient | Amazon ML Summer School 2026 |

## Projects

Click a project to open it.

<details open>
<summary><b>Music genre classifier</b>: names the genre of a mashup it has never heard</summary>

Each clip mixes drums, vocals, bass and other instruments from four different songs of one genre.

| Model | Validation macro F1 |
|---|---|
| CNN from scratch | 0.33 |
| ResNet-18, transfer learning | 0.60 |
| **Audio Spectrogram Transformer** | **0.988** |

The best model scored 0.905 on Kaggle's test clips.

[Try it](https://huggingface.co/spaces/Bhawnasharma27/Music-Genre-Classifier) · [Code](https://github.com/Bhawna2722/Music-Genre-Classifier) · `PyTorch` `Transformers` `librosa` `Weights & Biases`
</details>

<details>
<summary><b>Brain tumour classification</b>: 99.27% accuracy with a fair test</summary>

Splitting MRI slices at random can put the same patient in both training and test sets, which makes accuracy look better than it is. Our team at LNMIIT split 10,464 images by patient instead. The model fuses EfficientNet-B0 and Swin-Tiny with cross-attention, and reached a 0.979 macro F1.

[Try the demo](https://bhawna-sharma.vercel.app/#brain) · `PyTorch` `Grad-CAM`
</details>

<details>
<summary><b>Racial bias in face recognition</b>: research in progress</summary>

The same system can be accurate for one racial group and make far more mistakes on another. I work on this with a research team at Himachal Pradesh University, with a focus on accuracy for Indian faces. Results will follow once the work is published.

[Try the demo](https://bhawna-sharma.vercel.app/#bias) · `PyTorch` `OpenCV`
</details>

<details>
<summary><b>Plant leaf super-resolution</b>: 6th of 866 on Kaggle</summary>

A conditional GAN with 12 RRDB blocks turns a 32 × 32 leaf photo into a 128 × 128 one while keeping the diseased spots accurate. It beat the baseline by 8.3%.

[Try the demo](https://bhawna-sharma.vercel.app/#plant) · `PyTorch` `GANs`
</details>

<details>
<summary><b>Chest X-ray classification</b>: 20 conditions, including rare ones</summary>

EfficientNet-B4 fine-tuned on 51,043 X-rays across 20 very uneven classes, with a separate threshold tuned for each class.

[Try the demo](https://bhawna-sharma.vercel.app/#xray) · `PyTorch` `timm` `Albumentations`
</details>

<details>
<summary><b>Cinema audience forecasting</b>: how many people each theatre will draw</summary>

Joins 214,046 daily audience counts with 1.7 million bookings from two ticketing systems. Tuned XGBoost cut validation RMSLE from 0.663 (Lasso) to 0.615.

[Code](https://github.com/Bhawna2722/Cinema-Audience-Forecasting-ML-Project) · [Try the demo](https://bhawna-sharma.vercel.app/#cinema) · `XGBoost` `scikit-learn` `Pandas`
</details>

<details>
<summary><b>Placement portal</b>: campus hiring for students, companies and admins</summary>

Three roles with their own dashboards, plus automatic deadline reminders, monthly reports and CSV exports.

[Code](https://github.com/Bhawna2722/Placement-Portal-App) · [Try the demo](https://bhawna-sharma.vercel.app/#portal) · `Flask` `Vue.js` `Celery` `Redis`
</details>

## Experience

| When | Role | Where |
|---|---|---|
| Nov 2026 to now | **Computer Vision Research Intern** | Himachal Pradesh University |
| Oct to Dec 2026 | **Research and Development Intern** | Punjab Development Commission |
| Jun to Jul 2026 | **Summer Research Intern** | LNMIIT, Jaipur |
| Feb to May 2025 | **Python Developer Intern** | ERC Max Ventures |

## Tools

**Machine learning:** PyTorch, Hugging Face Transformers, OpenCV, scikit-learn, XGBoost, timm, librosa<br>
**Data:** Python, SQL, Pandas, NumPy, Matplotlib<br>
**Web:** Flask, Vue.js, Celery, Redis, SQLite, Streamlit
