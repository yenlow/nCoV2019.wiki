# About
Many scientists have come together to share their data, code and ideas openly and timely to fight the COVID-19 epidemic. 
Here I've gathered and incorporated snippets from several publications and repos (see Acknowledgments) and also experimented with methods inspired by their work or other related fields (e.g. Social Network Analysis, gene expression networks, compartmental modeling).

# What this repo does (so far)
1. Downloads line lists from [Google spreadsheet](https://docs.google.com/spreadsheets/d/1itaohdPiAeniCXNlntNztZ_oRvjh0HsGuJXUJWET008/edit#gid=0)
2. Sources R scripts to clean, preprocess and summarize data (from [beoutbreakprepared/nCoV2019](https://github.com/beoutbreakprepared/nCoV2019) 
and [jameshay218/case_to_infection](https://github.com/jameshay218/case_to_infection))
3. Alternatively, I've implemented that in Python to do #2 and identify determinants of death cases. 

As expected, risk factors are: 
- chronic illness
- being in Wuhan
- increasing age

# Other ideas to try (not done here)
Epidemiology has always thrived on big data. Even back in the 1840s, John Snow, the father of Epidemiology, cleverly collected addresses from the local water utility provider and created the first outbreak dot map which located the Cholera epicenter to be the water pump on Broad St in London.
Today, we have even more data publicly and readily available. If you chance upon good data pipelines to download and process corroborating data, pls suggest so in Issues or Wiki
- Social media data
- Traffic patterns
- Health utilization data

