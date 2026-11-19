PDFLATEX ?= pdflatex
OUT := ../output/pdf/optiver-2027-shanghai
BUILD := .build

.PHONY: all swe mle
all: swe mle

swe: $(OUT)/Junyi_Yang_Optiver_SWE.pdf
mle: $(OUT)/Junyi_Yang_Optiver_MLE.pdf

$(OUT)/Junyi_Yang_Optiver_SWE.pdf: swe.tex preamble.tex
	$(call compile_resume,swe)

$(OUT)/Junyi_Yang_Optiver_MLE.pdf: ml.tex preamble.tex
	$(call compile_resume,ml)

define compile_resume
mkdir -p "$(BUILD)" "$(OUT)"
$(PDFLATEX) -interaction=nonstopmode -halt-on-error -output-directory="$(BUILD)" $(1).tex
$(PDFLATEX) -interaction=nonstopmode -halt-on-error -output-directory="$(BUILD)" $(1).tex
cp "$(BUILD)/$(1).pdf" "$@"
endef
