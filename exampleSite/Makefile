# Hello Friend XT - exampleSite Makefile

# Version for `make install`: "latest" or a release tag such as v0.158.0
HUGO_VERSION ?= latest
HUGO_RELEASES := https://github.com/gohugoio/hugo/releases

# Every target except install and clean needs Hugo
HUGO := $(shell command -v hugo 2>/dev/null)
ifeq ($(HUGO)$(filter install clean,$(MAKECMDGOALS)),)
$(error "hugo executable not found. Install Hugo v0.158.0+ first.")
endif

# Use the checkout's own directory name, whatever it is called
THEME := $(notdir $(abspath ..))
FLAGS := --themesDir ../.. --theme $(THEME)
STRICT := --printPathWarnings --panicOnWarning

.PHONY: install serve build check clean

# For CI: installs the official .deb on Linux AMD64, after verifying its checksum
install:
	@set -eu; \
	if [ "$$(uname -sm)" != "Linux x86_64" ]; then \
		echo "make install only supports Linux AMD64. See https://gohugo.io/installation/"; \
		exit 1; \
	fi; \
	version="$(HUGO_VERSION)"; \
	if [ "$$version" = latest ]; then \
		version=$$(basename "$$(curl -fsSL -o /dev/null -w '%{url_effective}' $(HUGO_RELEASES)/latest)"); \
	fi; \
	deb="hugo_$${version#v}_linux-amd64.deb"; \
	sums="hugo_$${version#v}_checksums.txt"; \
	cd "$$(mktemp -d)"; \
	curl -fsSL --remote-name-all "$(HUGO_RELEASES)/download/$$version/$$deb" "$(HUGO_RELEASES)/download/$$version/$$sums"; \
	grep " $$deb$$" "$$sums" | sha256sum --check; \
	sudo dpkg -i "$$deb"; \
	hugo version

serve:
	$(HUGO) server $(FLAGS)

# Set BASE_URL to override the baseURL in config.toml
build:
	$(HUGO) $(FLAGS) --minify $(if $(BASE_URL),--baseURL "$(BASE_URL)")

check:
	$(HUGO) $(FLAGS) $(STRICT) --renderToMemory
	$(HUGO) $(FLAGS) $(STRICT) --renderToMemory --config config.toml,config.all-options.toml

clean:
	rm -rf ./public ./resources
