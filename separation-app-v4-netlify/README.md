# Should I Separate? - Version 4.0 Locked Source App

This version is built for Netlify and uses a strict source boundary.

## Strict source design
- Three foundational framework documents are stored in `netlify/functions/sources.json`.
- A bounded KJV verse library is stored in the same file.
- The function sends the locked sources with each question.
- The model is instructed to answer only from those locked sources.
- Displayed Scripture is filtered by the function so only verses in the locked KJV library can appear.
- If the sources do not provide enough information, the app should give limited guidance and direct the teen to a godly parent, pastor, or youth leader.

## Netlify setup
1. Upload this folder to Netlify.
2. Add environment variables:
   - `OPENAI_API_KEY`
   - `OPENAI_MODEL` optional, default `gpt-4.1-mini`
3. Deploy.

## No npm install required
There is no package.json. The Netlify Function uses built-in fetch.
