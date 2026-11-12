# How this repository was made

Each decision was fetched from the source named in README, at a paced rate; its text was converted to Markdown without changing the wording and committed as one file and one commit, dated (author date and the `In-force:` trailer) by the day it was decided, with `Source:` naming the page it came from. Built with Lexifina's rucaselaw scripts (fetch.py reads the portal's IPS API by kind and year; fetch_vs.py reads Internet Archive copies of vsrf.ru; build.py writes the history in date order and leaves out protected matters).
