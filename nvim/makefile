.DEFAULT_GOAL := all

SHELL = bash
NVIM ?= nvim

all: update

.PHONY: verify-ownership
verify-ownership:
	test -z "$(find -user root)"

ifneq ($(shell command -v $(NVIM) 2>/dev/null),)
update: verify-ownership
	nvim --headless "+Lazy! sync" +qa
else
update:
	@echo "$(NVIM) not installed, skipping"
endif

clean:
	rm -rf \
		lazy-lock.json \
		~/.local/share/nvim \
		~/.local/state/nvim
