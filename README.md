# AIRSTAGE Mini API

A minimal FastAPI backend for controlling Fujitsu AIRSTAGE air conditioners.

This project is used by ZeppOS App: \
https://github.com/chebishev/airstage-mini

Inspired by [pyairstage](https://github.com/danielkaldheim/pyairstage).

## Installation ##
0. Make sure that you have python installed and virtual environment: \
python -m virtualenv venv

1. Instal requirements: \
pip install -r requrements.txt

2. Check env_sample and fill the needed data and create .env file in the root directory:
- AIRSTAGE_API_KEY is needed only for security reasons. Otherwise everybody with access to your server can play with your AC.

Avoid http connections for production, because the API_KEY can be seen as plain text if someone is sniffing your network.
- AIRSTAGE_USERNAME and AIRSTAGE_PASSWORD are the key to your successful connection to the AC
- COUNTRY - I am not sure if there is right or wrong answer here. My observations are that only "eu" region is supported

3. Run the server: \
uvicorn app:app --reload

4. Access the server locally: \
http://127.0.0.1:8000/docs


## Demo API documentation ##
https://airstagemini-psjozjlcv-chebishev.vercel.app/docs

## Demo Video ##
[![YouTube](thumbnail.jpg)](https://youtu.be/ot1mcGl4_eYZw)
