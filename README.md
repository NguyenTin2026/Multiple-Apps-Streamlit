# Multipage App

This is a Streamlit multipage demo app with three sample pages.

## Pages

- `Hello.py` - Home page / welcome screen
- `pages/1_📈_Plotting_Demo.py` - Plotting Demo
- `pages/2_🌍_Mapping_Demo.py` - Mapping Demo
- `pages/3_📊_DataFrame_Demo.py` - DataFrame Demo

## Run locally

```bash
streamlit run Hello.py
```

## Requirements

At minimum, install:

- `streamlit`
- `pandas`
- `numpy`
- `pydeck`
- `altair`

You can create a `requirements.txt` file with these packages before pushing to GitHub / deploying to Streamlit Cloud.

## Notes

- `pages/` contains the multipage app files.
- `pages/.qodo/` is a hidden folder and is not part of the Streamlit app. Remove it or exclude it with `.gitignore` if it is not needed.
- The Mapping and DataFrame demos fetch data from the internet, so they require network access to run successfully.
