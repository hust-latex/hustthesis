ARG TEXLIVE_TAG
FROM registry.gitlab.com/islandoftex/images/texlive:${TEXLIVE_TAG}

RUN apt-get update \
	&& apt-get install -y --no-install-recommends \
		curl fonts-noto-cjk-extra git jq make qpdf unzip zip \
	&& rm -rf /var/lib/apt/lists/*
