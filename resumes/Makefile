ENGLISH = qd_en qr_en
CHINESE = qd_zh qr_zh
OUTPUT = ../output/pdf

.PHONY: all clean $(ENGLISH) $(CHINESE)
all: $(ENGLISH) $(CHINESE)

$(ENGLISH):
	mkdir -p .build/$@ $(OUTPUT)
	latexmk -pdf -interaction=nonstopmode -halt-on-error -outdir=.build/$@ $@.tex
	cp .build/$@/$@.pdf $(OUTPUT)/$@.pdf

$(CHINESE):
	mkdir -p .build/$@ $(OUTPUT)
	latexmk -xelatex -interaction=nonstopmode -halt-on-error -outdir=.build/$@ $@.tex
	cp .build/$@/$@.pdf $(OUTPUT)/$@.pdf

clean:
	rm -rf .build
