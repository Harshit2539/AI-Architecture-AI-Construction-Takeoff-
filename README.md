# AI Construction Takeoff

Upload a floor plan PDF, let a segmentation model find its regions, then click a region to get its area. The application around the model covers accounts, companies, teams, projects and bills of quantities (BOQ).

## How it works

1. The React app uploads a PDF to the Node.js API.
2. The Python service renders each page at 300 DPI and runs a YOLOv8 segmentation model on it.
3. Each region's pixel area is converted to square metres using the page DPI and the drawing scale.
4. Results are cached per page, so clicking the drawing returns the matching region without running the model again.

## Tech stack

| Part | Technology |
| --- | --- |
| `frontend/` | React, Vite, Tailwind CSS, Redux Toolkit, Apryse (PDFTron) WebViewer |
| `backend/` | Node.js, Express, MongoDB with Mongoose, JWT, Multer |
| `python/` | FastAPI, Ultralytics YOLO, OpenCV, PyMuPDF, Shapely, EasyOCR |
| `training/` | YOLOv8 segmentation training, LabelMe conversion and dataset scripts |

## Setup

You need Node.js, Python 3, MongoDB and [Poppler](https://poppler.freedesktop.org/) (used by `pdf2image`).

**Frontend**

```bash
cd frontend
npm install
npm start
```

Set `VITE_API_URL` and `VITE_PYTHON_API_URL` in `frontend/.env`.

**Backend**

```bash
cd backend
npm install
npm run dev
```

Set `MONGO_URI`, `JWT_SECRET`, `PYTHON_API` and `FRONTEND_URL` in `backend/.env`. Password reset email also needs `USE_SMTP`, `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER` and `SMTP_PASS`.

**Python service**

```bash
cd python
pip install fastapi uvicorn python-multipart ultralytics opencv-python-headless pymupdf pdf2image shapely easyocr pillow numpy
python main.py    # http://127.0.0.1:8000
```

Place trained weights at `python/best.pt`.

**Training**

```bash
cd training
pip install -r requirements.txt
python train.py
```

Update the dataset paths in `data.yaml` first. The classes are `door`, `window` and `zone`.

## Python API

| Method | Path | Purpose |
| --- | --- | --- |
| `POST` | `/ml-analyze-areas/` | Detect regions in a PDF and calculate their areas |
| `POST` | `/match-click/` | Return the region at, or nearest to, a clicked point |
| `GET` | `/` | Service status and whether the model is loaded |

## Current limitations

- The Mongoose files in `backend/models/` are not in the repository because `.gitignore` excludes every `models/` folder. The backend cannot start from a fresh clone without them.
- `backend/routes/boqRoutes.js` uses `require`, while the rest of the backend uses ES modules.
- Trained weights are not included.

## Dataset credit

`training/data.yaml` references the [CAD drawings dataset](https://universe.roboflow.com/kovarthan/cad-drawings-6hqfp/dataset/1) by kovarthan on Roboflow Universe.
