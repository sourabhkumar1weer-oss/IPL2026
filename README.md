# IPL Match Win Predictor

A Streamlit web app that estimates the chasing team's win probability in an IPL match using a trained machine-learning pipeline.

## Files
- `app.py`: Streamlit app
- `pipe.pkl`: trained prediction pipeline
- `requirements.txt`: Python dependencies
- `runtime.txt`: Python 3.11 runtime hint

## Run locally
```bash
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

## Deploy
Upload all files to a GitHub repository, then deploy that repository using Streamlit Community Cloud. Set the app entry point to `app.py`.

> The serialized model may require a scikit-learn version compatible with the version used when it was trained. If loading `pipe.pkl` raises a compatibility error, adjust the scikit-learn version accordingly.
