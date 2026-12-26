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

`index.html` is a single self-contained page with the data inside it. It is built elsewhere and copied here.

Contains HM Land Registry data © Crown copyright and database right 2026, licensed under the Open Government
Licence v3.0. Rents, earnings (Annual Survey of Hours and Earnings), Census 2021 and council boundaries: Office for
National Statistics, licensed under the Open Government Licence v3.0; boundaries contain OS data © Crown copyright
and database right 2026. Energy performance certificates, empty homes and dwelling stock: Ministry of Housing,
Communities and Local Government, licensed under the Open Government Licence v3.0.
