
FROM mcr.microsoft.com/devcontainers/java:1-21-bookworm

# 不要なYarnリポジトリを無効化
RUN find /etc/apt/sources.list.d/ -type f \
    -exec grep -l "dl.yarnpkg.com" {} \; \
    | xargs -r rm -f

# PostgreSQLクライアントをインストール
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
       postgresql-client \
       git-lfs \
    && rm -rf /var/lib/apt/lists/*
