FROM mcr.microsoft.com/devcontainers/base:ubuntu-22.04

# Replace slow default archive with US mirror (or use your country code like 'de.', 'uk.')
RUN sed -i 's/archive.ubuntu.com/us.archive.ubuntu.com/g' /etc/apt/sources.list \
    && sed -i 's/security.ubuntu.com/us.archive.ubuntu.com/g' /etc/apt/sources.list

# Optional: Run an update to ensure new sources work
RUN apt-get update
