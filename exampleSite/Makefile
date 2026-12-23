# Hello Friend XT - exampleSite Makefile

HUGO := $(shell command -v hugo 2>/dev/null)
ifndef HUGO
$(error "hugo executable not found. Install Hugo v0.158.0+ first.")
endif

# Use the checkout's own directory name, whatever it is called
THEME := $(notdir $(abspath ..))
FLAGS := --themesDir ../.. --theme $(THEME)
STRICT := --printPathWarnings --panicOnWarning

.PHONY: serve build check clean

serve:
	$(HUGO) server $(FLAGS)

build:
	$(HUGO) $(FLAGS) --minify

check:
	$(HUGO) $(FLAGS) $(STRICT) --renderToMemory
	$(HUGO) $(FLAGS) $(STRICT) --renderToMemory --config config.toml,config.all-options.toml

clean:
	rm -rf ./public ./resources
