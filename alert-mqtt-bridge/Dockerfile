FROM python:3.15-alpine@sha256:93eab76ffab2e66f6de1d23462282416ab6f0d99938f18d5f2d2ba4fc3845b23 AS builder
WORKDIR /build
COPY requirements-build.txt requirements.txt requirements-tls.txt ./
RUN python -m pip install --no-cache-dir --require-hashes --only-binary=:all: -r requirements-build.txt \
    && python -m pip download --no-cache-dir --require-hashes --only-binary=:all: --dest /wheels -r requirements-tls.txt \
    && python -m pip wheel --no-cache-dir --require-hashes --no-deps --no-build-isolation --wheel-dir /wheels -r requirements.txt

FROM python:3.15-alpine@sha256:93eab76ffab2e66f6de1d23462282416ab6f0d99938f18d5f2d2ba4fc3845b23
COPY --from=builder /wheels /wheels
RUN python -m pip install --no-cache-dir --no-index --no-deps /wheels/*.whl \
    && rm -rf /wheels
COPY relay.py tls_policy.py /app/
WORKDIR /app
RUN addgroup -S relay && adduser -S -G relay relay
USER relay
EXPOSE 8095
CMD ["python3", "-u", "relay.py"]
