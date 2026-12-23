# Hello Friend XT - exampleSite Makefile

HUGO := $(shell command -v hugo 2>/dev/null)
ifndef HUGO
$(error "hugo executable not found. Install Hugo v0.158.0+ first.")
endif

THEMES_DIR := ../..

.PHONY: serve build check clean

serve:
	$(HUGO) server --themesDir $(THEMES_DIR)

build:
	$(HUGO) --themesDir $(THEMES_DIR) --minify

check:
	$(HUGO) --themesDir $(THEMES_DIR) --printPathWarnings --panicOnWarning

clean:
	rm -rf ./public ./resources
