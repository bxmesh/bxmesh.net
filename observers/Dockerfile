# bxmesh.net/join and /admin: apply for an MQTT login; approvals at /admin.
FROM python:3.13.18-slim-trixie@sha256:8ecf205d1da0963036b80808e1d91b2a92c6eb305ecf9e663b5b4934e33d0f1f
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py gunicorn.conf.py ./
COPY templates templates
ENV PYTHONUNBUFFERED=1
# Not root: the dmz zone's Pod Security is restricted. A numeric user, so the
# kubelet can check it; the chart sets the same uid and gives its volume and
# secrets to its group (fsGroup).
USER 10001:10001
# One worker: the app runs one background poller and writes one SQLite file.
# gunicorn.conf.py: the access log without the email links' tokens.
CMD ["gunicorn", "--config", "gunicorn.conf.py", "--workers", "1", "--threads", "4", "--bind", "0.0.0.0:8080", "--access-logfile", "-", "app:app"]
