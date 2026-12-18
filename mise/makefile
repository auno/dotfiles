.DEFAULT_GOAL := all
SHELL = bash
MISE ?= mise

.PHONY: all
all: update

.PHONY: update
ifneq ($(shell command -v $(MISE) 2>/dev/null),)
update:
	( . <("$(MISE)" env --cd "$(HOME)" | grep 'export MISE_'); "$(MISE)" self-update --yes )
	( . <("$(MISE)" env --cd "$(HOME)" | grep 'export MISE_'); "$(MISE)" upgrade )
else
update:
	@echo "$(MISE) not installed, skipping"
endif

.PHONY: clean
clean:
	rm -f $(ARTIFACTS)
