# bxmesh.net/repeaters/: the backbone list, fetched from CoreScope in the background (backbone.py).
# The observers image's own base; the standard library only.
FROM python:3.15.3-slim-trixie@sha256:0f67aa500f18586fe4e9bb124c4431661e28e5254fddab76027fc8b8fc751b8a
WORKDIR /app
COPY backbone.py .
ENV PYTHONUNBUFFERED=1 PYTHONDONTWRITEBYTECODE=1
# nginx's user (uid 101): it runs in the site pod, which the chart runs as 101 throughout.
USER 101:101
CMD ["python", "/app/backbone.py"]
