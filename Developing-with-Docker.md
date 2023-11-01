To build a Docker image from the source code:

1. Clone this repository and navigate into it.

2. Build the Docker image.
```bash
docker image build -t andromeda .
```

3. Optionally, set your environment variables in `.env`. See the section below for more information.
```bash
cp example.env .env # uses the provided example environment variables
```

4. Run the Docker container.
```bash
docker container run --env-file .env -p 7860:7860 andromeda
```

5. Prepare a simple Dockerfile in a Hugging Face Space. For example:
```Dockerfile
FROM ghcr.io/Imageomics/Andromeda:latest
```

If you are interested in running your own QUEST-like class with your own satellite data CSV, you could create a few line Dockerfile, add your CSV, and host your own version Andromeda on your HF account.
Settings for the app can be changed in `.env`.
Options for `.env`:
- BACKEND_WORKERS - number of [workers used by gunicorn](https://docs.gunicorn.org/en/latest/run.html#commonly-used-arguments)
- ANDROMEDA_RGB_SATELLITE_URL - URL pointing to a CSV file for joining RGB data