# Zamboanga Peninsula Moto-Rider Road & Air Watch

**Live App:** https://rhyvokai-ipil-moto-rider-watch.vercel.app/

## Question Answered
How do hourly rainfall, crosswind gusts, road visibility, and roadside air particulates (PM10, PM2.5, and road dust) affect motorcycle riding safety across Ipil and Zamboanga Peninsula highway routes?

## Public APIs Used
1. **Open-Meteo Weather & Visibility Forecast API** (Keyless, CORS-enabled, 7-day hourly wind gusts, precipitation, and visibility)
   - Example URL: `https://api.open-meteo.com/v1/forecast?latitude=7.78&longitude=122.59&hourly=precipitation,wind_gusts_10m,visibility&timezone=Asia/Manila`
2. **Open-Meteo Air Quality & Dust API** (Keyless, CORS-enabled, hourly PM10, PM2.5, and surface dust concentrations)
   - Example URL: `https://air-quality-api.open-meteo.com/v1/air-quality?latitude=7.78&longitude=122.59&hourly=pm10,pm2_5,dust&timezone=Asia/Manila`

## Chart Selection Rationale
- **Chart 1 (Hourly Wind Gusts Line + Precipitation Bars, Dual Y-Axes):** Wind gusts (km/h) flow continuously over time and are best encoded via line position to spot sudden crosswinds, while hourly precipitation (mm) is a discrete hourly total best encoded via bar length to assess wet-asphalt traction. Separate left and right Y-axes prevent millimeter rain bars from being compressed by the wind-gust scale.
- **Chart 2 (Hourly Highway Visibility Line Chart):** Visibility converted from meters to kilometers (km) is a continuous quantitative measure over time, so vertical position along a connected line reveals low-visibility fog or rain windows.
- **Chart 3 (Hourly Roadside Particulates & Dust Multi-Line Chart):** PM10, PM2.5, and road dust all share the same quantitative unit (µg/m³) over time, so plotting three lines on a common vertical scale uses position and color hue to compare exhaust vs. dust exposure.