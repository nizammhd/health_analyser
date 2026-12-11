# Blood Work Analyzer

A Streamlit app that uses Google's Gemini API to summarize pasted blood-work reports and suggest an Indian diet plan.

## Run locally

1. Install Python 3.10 or later.
2. Install dependencies:

   ```powershell
   python -m pip install -r requirements.txt
   ```

3. Create a `.env` file in this directory with your Google API key:

   ```text
   GOOGLE_API_KEY=your-google-api-key
   ```

4. Start the app:

   ```powershell
   python -m streamlit run app.py
   ```

## Deploy on Streamlit Community Cloud

1. Push this directory's contents to a GitHub repository.
2. In [Streamlit Community Cloud](https://share.streamlit.io/), create an app from that repository and select `app.py` as the main file.
3. In the app settings, add this under **Secrets**:

   ```toml
   GOOGLE_API_KEY = "your-google-api-key"
   ```

Do not commit `.env` or API keys. Reports entered into the app are sent to Google's Gemini API for analysis; use only data you are authorized to share.
