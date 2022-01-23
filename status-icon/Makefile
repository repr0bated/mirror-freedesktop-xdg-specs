all: html/status-icon-spec.html

html/status-icon-spec.html: status-icon-spec.rst
	rst2html --stylesheet-file=../web-export/simple.css $< $@

gen/org.freedesktop.StatusIcon.rst: org.freedesktop.StatusIcon.xml
	mkdir -p gen
	# Note RST generation requires GLib 2.72
	gdbus-codegen --output-directory=gen --generate-rst 'xdg' $<
