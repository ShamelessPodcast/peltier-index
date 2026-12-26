# Peltier Index map

Gross and net rental yield for every council in England and Wales, by number of bedrooms, with bedroom,
budget, profit margin and rent / local pay sliders. Open the map at https://shamelesspodcast.github.io/peltier-index/

- **Sales:** HM Land Registry Price Paid Data, standard sales of existing homes, August 2025 to July 2026.
- **Bedrooms:** estimated from energy performance certificates, calibrated to Census 2021 bedroom counts.
- **Rents:** ONS Price Index of Private Rents, average agreed (not asking) rents.
- **Yield:** 12 months' rent ÷ median sale price. Net yield = gross yield × profit margin.
- **Rent / pay:** 12 months' rent ÷ median gross annual pay of full-time employees living in the council
  (ONS Annual Survey of Hours and Earnings 2026, provisional). One earner, before tax; about 30% is the usual
  line for an affordable rent.
- **Empty homes:** homes empty and substantially unfurnished for more than six months (council tax records,
  MHCLG Live Table 615, October 2026), and that as a share of all homes (MHCLG dwelling stock, 2025). England only.

## How to use the sliders

- **Bedrooms:** drag the two handles to pick one bedroom count or a range (such as 2 to 3). Prices and rents
  are compared for homes with the same number of bedrooms. Handles at 1 and 4+ show all homes.
- **Budget:** drag left to set the most you would pay. Councils whose typical price is higher turn grey and
  leave the ranking. All the way right means any price.
- **Profit margin:** the share of rent kept after running costs (letting fees, repairs, insurance, empty
  months; not mortgage costs). Drag left to allow for higher costs and see net yield; 100% is gross yield.
- **Rent / local pay:** drag left to grey out councils where a year's rent takes more than that share of a
  local full-time worker's pay. About 30% is the usual line for an affordable rent.

Point at a council on the map for its numbers, or tap it to see every bedroom count. Sliders also move with
the arrow keys once selected.

`index.html` is a single self-contained page with the data inside it. It is built elsewhere and copied here.

Contains HM Land Registry data © Crown copyright and database right 2026, licensed under the Open Government
Licence v3.0. Rents, earnings (Annual Survey of Hours and Earnings), Census 2021 and council boundaries: Office for
National Statistics, licensed under the Open Government Licence v3.0; boundaries contain OS data © Crown copyright
and database right 2026. Energy performance certificates, empty homes and dwelling stock: Ministry of Housing,
Communities and Local Government, licensed under the Open Government Licence v3.0.
