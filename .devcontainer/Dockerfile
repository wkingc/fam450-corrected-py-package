FROM node:22-bookworm-slim AS codex
RUN npm install --global @openai/codex && codex --version

FROM python:3.15-slim-bookworm
RUN apt-get update \
    && apt-get install -y --no-install-recommends git openssh-client ripgrep libstdc++6 \
    && rm -rf /var/lib/apt/lists/* \
    && useradd -m -s /bin/bash vscode

COPY --from=codex /usr/local/bin/node /usr/local/bin/node
COPY --from=codex /usr/local/lib/node_modules/@openai /usr/local/lib/node_modules/@openai
RUN ln -s /usr/local/lib/node_modules/@openai/codex/bin/codex.js /usr/local/bin/codex

USER vscode
ENV VIRTUAL_ENV=/home/vscode/venv
ENV PATH="${VIRTUAL_ENV}/bin:${PATH}"
RUN python -m venv "$VIRTUAL_ENV"
RUN --mount=type=tmpfs,target=/tmp CODEX_HOME=/tmp codex --version
