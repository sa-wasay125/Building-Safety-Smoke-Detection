<p align="center">
  <img src="docs/cover.webp" alt="SmokeGuard AI marking smoke in a photo of a building" width="720">
</p>

# SmokeGuard AI

**Finds fire and smoke in two ways: from live sensor readings, and from photos.**

Final-year team project (B.E. Computer Science, AI & ML) at Lords Institute of Engineering and Technology, Hyderabad, 2025–2026. I was the **full stack developer**. This is my fork of the [team repository](https://github.com/MOHD-OMER/Building-Safety-Smoke-Detection).

## What it does

| | |
|---|---|
| **Sensor check** | Enter 13 sensor readings (temperature, humidity, CO₂, particles and more), pick one of seven trained classifiers and get a fire or no-fire result |
| **Photo check** | MobileNetV2 decides whether a photo shows fire, and YOLOv8 draws boxes around the fire and smoke |
| **Two portals** | Users register and make predictions; an admin approves accounts |
| **Training page** | Retrain all seven classifiers in the browser and compare their scores |

## Screenshots

| Photo check: fire found | YOLOv8 marking fire and smoke |
|---|---|
| ![Fire detected in a photo](screenshots/12_cnn_fire.png) | ![Boxes around fire and smoke](screenshots/14_yolo_bbox.png) |

| Sensor check | Training and comparing models |
|---|---|
| ![Sensor prediction showing smoke](screenshots/11_sensor_smoke.png) | ![Training results for seven models](screenshots/09_model_training.png) |

<details>
<summary><b>More screens</b></summary>

| | |
|---|---|
| ![Home page](screenshots/01_homepage.png) | ![User home](screenshots/07_user_home.png) |
| ![Dataset browser](screenshots/08_dataset_view.png) | ![Admin dashboard](screenshots/05_admin_dashboard.png) |
| ![Registered users](screenshots/06_registered_users.png) | ![Photo check with no smoke](screenshots/13_cnn_no_smoke.png) |

</details>

## Results

**Photos:** MobileNetV2 reached **96.98% validation accuracy**.

**Sensors:** seven classifiers on 62,630 readings, split 80/20.

| Model | Precision | Recall | F1 | AUC-ROC |
|---|---|---|---|---|
| Random Forest | ~100% | ~100% | ~100% | ~100% |
| Gradient Boosting | ~100% | ~100% | ~100% | ~100% |
| KNN | ~100% | ~100% | ~100% | ~100% |
| SVM | ~100% | ~99.9% | ~100% | ~100% |
| AdaBoost | ~99.9% | ~99.9% | ~99.9% | ~100% |
| Decision Tree | ~99.9% | ~99.9% | ~99.9% | ~99.9% |
| Logistic Regression | ~99.3% | ~99.0% | ~99.1% | ~99.9% |

The training and test rows come from the same dataset, so expect lower scores in a new building.

## How it works

```mermaid
flowchart LR
    A[13 sensor readings] --> B[Scale] --> C[One of seven<br/>classifiers] --> D[Fire or no fire]
    E[Photo] --> F[MobileNetV2] --> D
    E --> G[YOLOv8] --> H[Boxes around<br/>fire and smoke]
```

Built with Django 5.2, scikit-learn, TensorFlow 2.10, YOLOv8, Bootstrap 5 and SQLite.

## Run it

You need Python 3.10. The trained models are included, so there's nothing to train first.

```bash
git clone https://github.com/sa-wasay125/Building-Safety-Smoke-Detection.git
cd Building-Safety-Smoke-Detection
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

Before `runserver`, create a file named `.env` next to `manage.py` containing the line `DEBUG=True`. Then open http://127.0.0.1:8000. The admin page is at `/admin-login/`, with `admin` / `admin` for local use.

Before putting it online, set these as environment variables on your host:

| Variable | Value |
|---|---|
| `SECRET_KEY` | A long random string |
| `DEBUG` | `False` |
| `ADMIN_USERNAME`, `ADMIN_PASSWORD` | Your own admin login |

The hosted demo is offline at the moment.

<details>
<summary><b>Troubleshooting</b></summary>

### `libGL.so.1: cannot open shared object file`

**Cause:** `ultralytics` imports `opencv-python` (GUI build) which requires OpenGL — not available on headless Linux servers.

**Fix:**
```bash
pip uninstall opencv-python -y
pip install opencv-python-headless==4.8.1.78 --no-deps --force-reinstall
pip install numpy==1.26.4 --force-reinstall
```


### `numpy` version conflicts after OpenCV reinstall

**Cause:** `opencv-headless` may pull a newer NumPy (2.x) which breaks TensorFlow 2.10.

**Fix:**
```bash
pip install numpy==1.26.4 --force-reinstall
```


### `CSRF verification failed` (403 error) on Railway

**Cause:** Railway sits behind a reverse proxy and Django blocks cross-origin form submissions.

**Fix:** Ensure `settings.py` contains:
```python
CSRF_TRUSTED_ORIGINS = ['https://*.up.railway.app']
SECURE_PROXY_SSL_HEADER = ('HTTP_X_FORWARDED_PROTO', 'https')
```


### Railway uses Python 3.13 instead of 3.10

**Cause:** Railway's Railpack defaults to the latest Python version. TensorFlow 2.10 only supports Python 3.7–3.10.

**Fix:** Ensure `.python-version` file exists in the project root:
```
3.10.13
```


### `torch` download times out during Railway build

**Cause:** Default PyTorch pulls the full GPU build (~915 MB).

**Fix:** Install CPU-only PyTorch from the official wheel index:
```bash
pip install torch --index-url https://download.pytorch.org/whl/cpu
```


### `cnn_model.h5` not found

**Cause:** The CNN model has not been trained yet, or the file was not committed to the repository.

**Fix:**
```bash
python train_cnn.py
```
Ensure the generated `media/cnn_model.h5` file is committed to git (it is under 100 MB and within GitHub's limit).


### Static files not loading on Railway (`404` for CSS/JS)

**Cause:** Django does not serve static files in production (`DEBUG=False`) without a dedicated handler.

**Fix:** Ensure `WhiteNoise` is installed and configured in `settings.py`:
```python
MIDDLEWARE = [
    'whitenoise.middleware.WhiteNoiseMiddleware',
    # ...
]
STATICFILES_STORAGE = 'whitenoise.storage.CompressedManifestStaticFilesStorage'
```

</details>

## Team

| Name | Role |
|---|---|
| M.A. Omer | Machine learning and deep learning |
| Syed Abdul Wasay | Full stack development |
| Syed Afeef ul Luqman | Testing and quality |
| Mohammed Muneebuddin Ahmed | Documentation and research |

Guided by Dr. Mohammed Tajuddin and Dr. Abdul Rasool MD, Department of CSE (AIML).

## License

[MIT](LICENSE)
