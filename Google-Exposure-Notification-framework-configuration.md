For apps using the Google EN framework, we expect to see according to the [spec](https://www.google.com/covid19/exposurenotifications/) and in particular the [Android API](https://static.googleusercontent.com/media/www.google.com/en//covid19/exposurenotifications/pdfs/Android-Exposure-Notification-API-documentation-v1.3.2.pdf) many parameters configured on a very regular basis, all highlighted in **bold** below. **Most of these parameters would be passed from the server to the app, not baked into the open sourced app code. **

The first, **`minimumRiskScore​`** (integer) specifies how strong a calculated risk needs to be in order to be recorded, exposure incidents with scores lower than this are simply excluded.

The `RiskScore​` is calculated as `​attenuationScore​ * ​daysSinceLastExposureScore​ * ​durationScore​ * transmissionRiskScore`. The ​`RiskScore`​ value ranges from 0-4096.

- `attenuationScore` is calculated using
  - some **`attenuationScores`​**, scores (0-8) for attenuation buckets, an array in which you specify how much risk to associate with the Bluetooth attenuation value from an exposure
  - `​attenuationWeight` is reserved for future use, a weight to apply to the attenuation score. Must be in the range 0-100
- `daysSinceLastExposureScore`
  - some **`daysSinceLastExposureScores`​**, an array of scores (0-8) in which you specify how much risk to associate to an exposure based on the number of days since the exposure happened. 
  - `daysSinceLastExposureWeight`​ field is reserved for future use
- `durationScore`
  - some **`durationScores`​**​, an array of scores (0-8) in which you specify how much risk to associate with an exposure based on the duration of the exposure. 
  - `durationWeight`​ field is reserved for future use.
- `transmissionRiskScore`
  - some **`transmissionRiskScores`​**, an array of custom values (0-8) that specify how much risk to associate with a risk factor you designate. For example, you might associate the Highest Risk value with a user who has recently tested positive,and the Medium Risk for a user who came into contact with a positively-diagnosed person. These would be custom values defined by the app.

In addition, for each exposure event it is possible to get an `ExposureSummary`. In particular this includes for each exposure an `attenuationDurations` at three bands, defined using **`durationAtAttenuationThresholds`​**​, a two-value array that specifies the low threshold (index 0) and the high threshold (index 1). In each band, an aggregation of duration is performed. 

