DUCKTYPE = ducktype
YELP_BUILD = yelp-build

%.page: %.duck
	$(DUCKTYPE) -o $@ $<

%.html: %.page
	$(YELP_BUILD) html $<

term-intent.html: term-intent.page

all: term-intent.html
