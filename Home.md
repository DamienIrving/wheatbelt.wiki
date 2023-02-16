## Initial discussion (July 2021)

The Australian Bureau of Agricultural and Resource Economics and Sciences (ABARES) defines a set of Australian broadacre zones and regions. (Download shapefiles [here](https://www.agriculture.gov.au/abares/research-topics/surveys/farm-survey-data).) They are referred to as the Australian Agricultural and Grazing Industries Survey (AAGIS) zones and regions (see [here](https://www.awe.gov.au/abares/research-topics/surveys/farm-definitions-methods#regions)).

From the ABARES regions we define three regions on the CAFE grid.
See [`define_regions.ipynb`](https://github.com/DamienIrving/wheatbelt/blob/master/define_regions.ipynb).

[Here's an image](https://www.agriculture.gov.au/sites/default/files/images/ag-snapshot-2021-2-01.jpg)
showing how vegetation maps onto the wheat/sheep region.

The variable to start with is rainfall/drought.
Use observations from the
[Australian Gridded Climate Data (AGCD)](http://www.bom.gov.au/climate/austmaps/about-agcd-maps.shtml) dataset
to find a time period / historical event of interest (e.g. 3 year accumulated rainfall).
The millennium drought or the more recent one around 2017 could be good candidates.

It would be worth looking at annual rainfall as well as growing season only (April-October everywhere),
although rainfall outside growing season (especially in the north east) is important too. 

The historical drought of interest would ideally correspond to a period low grain yield.
Rebecca has a colleague who might be able to provide an analysis of
[grain yield data](https://www.indexmundi.com/agriculture/?country=au&commodity=wheat&graph=production)
with non-climate related factors removed.

If we were interested in a multi-variate/compound analysis down the track,
temperature extremes (< 0C or > 32C) during the growing season would be the other variable besides drought.
Frost during flowering (Aug-Oct?) is especially bad,
but frost is a particularly tricky variable to work with.

## Group discussion (November 2021)

Initial results show that the need to import wheat appears to be closely linked to low rainfall over the wheatbelt region.

2019 was exceptionally dry (1 in 2000+ year event) due to compounding exceptionally low rainfall in north-east and very low rainfall in south-west (correlation between the two regions in obs is low).

Further analysis that could be conducted:
- Tercile plots for three regions (then composite SST and geopotential height plots for extremes)
  - SST composites for Jan-Mar (ENSO) and Aug-Dec (IOD)
  - Z500 anomaly composites for MAM, JJA, SON (SAM)
- Bumper years / very wet years (is very wet bad)?
- Rainfall deficit plots?
- Ask Rebecca about yield data (and where in space is most of the yield).
- Limit composites to rainy part of the year?

## Group discussion (January 2022)

- Do the synchronicity analysis with quintiles (or even smaller segmentation).
- Add sequencing analysis: e.g. what is the probability of dry followed by dry again (drought mission would be interested in this type of analysis).
- Add a storm track metric to the composite analysis (maybe eddy kinetic energy, or a daily 500-1000 hPa thickness threshold for storm activity)
- Rebecca can get grain yield data for each state a long way back in time
- Submit to a journal like [Agricultural and Forest Meteorology](https://www.journals.elsevier.com/agricultural-and-forest-meteorology), [International Journal of Biometeorology](https://www.springer.com/journal/484) or [Global Change Biology](https://onlinelibrary.wiley.com/journal/13652486)

## Email correspondence with Rebecca Darbyshire (January 2022)

Rebecca provided yield data that could be used to look at the relationship between rainfall and wheat yield (see `/data`).
She made the following comments:
- "I would suggest the analysis be conducted in terms of t/ha (I haven’t calculated these but obviously straight forward)."
- "There is an ‘issue’ with using long-term data as changes to farming techniques, varieties etc have improved efficiencies through time. An option to get around this is to detrend the data (precedence attached) but I’m not sure how that works with your analyses. So let’s see how it goes as is before introducing more complexity."
- An example paper is [Nicholls (1997)](https://www.nature.com/articles/387484a0)

## Other thoughts

We could possibly produce a weighted average rainfall, which each grid point is weighted by the density of dryland cropping (for instance) in that grid point. Data about the predominant land use across Australia can be found at: https://doi.org/10.25814/aqjw-rq15

It might be worth trying to find data on grain imports and/or total grain yields. The [ABARES data page](https://www.agriculture.gov.au/abares/research-topics/agricultural-outlook/data) might have the yields. [IndexMundi](https://www.indexmundi.com/agriculture/?country=au&commodity=wheat&graph=imports) has imports data but I'm not sure how accurate they are because they have non-zero values for many years (although 2019 is a huge outlier).  

https://www.abs.gov.au/statistics/standards/australian-statistical-geography-standard-asgs-edition-3/jul2021-jun2026/access-and-downloads/digital-boundary-files