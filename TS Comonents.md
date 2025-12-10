Trend:
    ![alt text](<RM Trend.png>)
    Transport demand shows a long-term upward trend post-2021 after the COVID downturn.
    Usage in 2023–2024 approaches pre-pandemic levels, indicating system recovery.

    Using a 30-day rolling mean, the long-term trend clearly shows three phases:
    Stable high usage before 2020 with average Rapid Route volume between 18k–22k.
    A sharp structural collapse during early 2020, where the smoothed trend drops by more than 80%, confirming the COVID-19 impact.
    A steady recovery from late 2020 to 2022, where the trend climbs from ≈2k to ≈14k.
    Post-2023 stabilisation, where the trend flattens at 14k–17k, showing the system reaching a new equilibrium close to pre-COVID levels.

Seasonality:
    ![alt text](<Weekly Seasonality.png>)
    Strong weekly seasonality (weekday peaks, weekend drops).
    School transport shows pronounced annual seasonality aligned with academic calendars.
    Peak service follows daily office-hour cycles.
    Seasonality Insight (ACF-Proven):

    The autocorrelation function (ACF) computed for the Rapid Route time series shows:
        A dominant spike at lag = 7, indicating that the value on any given day is strongly correlated with the value exactly 7 days earlier.
        Repeating peaks at multiples of 7 (14, 21, 28, …), which is a classic signature of weekly periodicity.
        These peaks extend beyond the 95% confidence interval, confirming that the weekly pattern is statistically significant and not due to random noise.

    School Transport (Annual Seasonability)
        Drops can be seen during the holiday months like December-January and April
        This clearly explains that the school transport is not used during holidays

Cyclicity:
    Cyclicity Insight (Peak Detection Proof):
    ![alt text](<Cyclicity Peak.png>)

    To confirm medium-term cyclical behaviour, peaks were extracted from the 90-day smoothed series using scipy.signal.find_peaks. The detected peaks occur at irregular intervals, approximately every 4–6 months, across the entire 2019–2024 timeline. The spacing between peaks is non-uniform and changes in both frequency and amplitude, which distinguishes these fluctuations from seasonality. Seasonal patterns occur at fixed intervals (e.g., weekly or yearly), whereas the irregular multi-month spacing observed here is characteristic of cyclical behaviour driven by external factors such as academic semesters, tourism, or broader economic conditions.

Structural Breaks:
    ![alt text](<Structural Break (Covid).png>)
    The graph marks the covid time and shows a sharp decline immediately. This marks a structural break in the given dataset

Volatility:
    ![alt text](Volatality.png)
    Volatility in transport usage was analysed using a 30-day rolling standard deviation. The results show distinct volatility regimes:
    Pre-COVID (2019–early 2020):
        Rolling standard deviation remained high (≈7000–9000), indicating strong fluctuations driven by weekday–weekend variation and high commuter demand.
    COVID Lockdown (2020):
        Volatility drops sharply to near-zero levels, confirming an extreme stability caused by the collapse of transport activity during the lockdown. This represents a clear volatility shock.
    Recovery Phase (2021):
        Volatility increases gradually as transport services resume, reflecting partial restoration of travel patterns.
    Post-2022 Stabilisation:
        The volatility stabilises in the range of 4500–6500, suggesting the system has reached a new equilibrium. Moderate periodic peaks in volatility correspond to school openings, holiday periods, and operational changes.