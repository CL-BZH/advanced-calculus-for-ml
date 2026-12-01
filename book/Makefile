# Build the book:              make
# Build a single chapter:      make chapter CH=chapters/07-cnn-vision/04-fully-convolutional
# Remove auxiliary files:      make clean
MAIN = main

.PHONY: all chapter clean distclean

all:
	@rm -f includeonly.tex
	latexmk -pdf -interaction=nonstopmode -halt-on-error $(MAIN).tex

chapter:
	@test -n "$(CH)" || (echo "usage: make chapter CH=chapters/<part>/<chapter>"; exit 1)
	@echo '\includeonly{$(CH)}' > includeonly.tex
	latexmk -pdf -interaction=nonstopmode -halt-on-error -jobname=chapter $(MAIN).tex
	@rm -f includeonly.tex

clean:
	latexmk -c $(MAIN).tex
	latexmk -c -jobname=chapter $(MAIN).tex
	find chapters -name '*.aux' -delete

distclean: clean
	rm -f $(MAIN).pdf chapter.pdf

# Cheat sheets (after the book: their numbers come from main.aux).
SHEETS = $(wildcard cheatsheets/[0-9A-Z]*.tex)

.PHONY: cheatsheets
cheatsheets: all
	for f in $(SHEETS); do \
	  latexmk -pdf -interaction=nonstopmode -halt-on-error \
	    -outdir=cheatsheets $$f || exit 1; \
	done
	latexmk -pdf -interaction=nonstopmode -halt-on-error \
	  -outdir=cheatsheets cheatsheets/all.tex
