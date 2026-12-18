FROM python:3.13.11-slim
# from copy from another docker
COPY --from=ghcr.io/astral-sh/uv:latest /uv /bin/

WORKDIR /code
ENV PATH="/code/.venv/bin:$PATH"

COPY pyproject.toml .python-version uv.lock ./
RUN uv sync --locked

 #this is saying to copy this from the folder
COPY pipeline.py .

ENTRYPOINT ["python", "pipeline.py"]