# AI Campaign Strategist

A Streamlit app that helps build campaign strategies and evaluate campaign performance.

## Features
- Audience segmentation with needs, motivations, barriers and messaging
- Positioning, message pillars and creative campaign concepts
- Channel strategy across awareness, consideration and conversion
- Budget allocation in percentages and rupees
- Week-by-week campaign calendar
- KPI, tracking and A/B testing framework
- Campaign evaluation with CTR, CPC, CPA and ROAS calculations
- AI diagnosis, optimisation experiments and a two-week action plan

## Deploy on Streamlit Community Cloud
1. Create a **new, empty GitHub repository** named `ai-campaign-strategist-new` (or another name).
2. Extract this ZIP and upload the four files from this folder to the **root** of the repository.
3. Commit the files to the `main` branch.
4. Open https://share.streamlit.io/ and sign in with GitHub.
5. Select **Create app**, choose the new repository, branch `main`, and main file path `app.py`.
6. In **Advanced settings → Secrets**, add:

   `OPENAI_API_KEY = "your_api_key"`

7. Deploy the app.

Get an API key at https://platform.openai.com/api-keys. API usage is billed separately from a ChatGPT subscription. Never upload your API key to GitHub.

## Creator credit
The app includes a Streamlit-native footer at the bottom of the page: **created by aneri shah | 2511192)**.

## Notes
- Audience segments and campaign concepts are hypotheses unless validated with research.
- Channel costs are planning estimates, not live media-buying quotes.
- ROAS is revenue divided by ad spend; it is not profit or proof of incrementality.
