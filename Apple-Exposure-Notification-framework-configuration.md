The [Apple contact-tracing portal](https://www.apple.com/covid19/contacttracing) explains Apple's approach, and in particular its [Apple Framework API](https://developer.apple.com/documentation/exposurenotification).

## Operation overview
### Configuration
All the configuration is done through [ENExposureConfiguration](https://developer.apple.com/documentation/exposurenotification/enexposureconfiguration), and in particular:
* `ENExposureConfiguration`.**[`attenuationLevelValues`](https://developer.apple.com/documentation/exposurenotification/enexposureconfiguration/3586319-attenuationlevelvalues)**, 
* `ENExposureConfiguration`.**[`daysSinceLastExposureLevelValues`](https://developer.apple.com/documentation/exposurenotification/enexposureconfiguration/3586320-dayssincelastexposurelevelvalues)**,
* `ENExposureConfiguration`.**[`durationLevelValues`](https://developer.apple.com/documentation/exposurenotification/enexposureconfiguration/3586321-durationlevelvalues)**, 
* `ENExposureConfiguration`.**[`transmissionRiskLevelValues`](https://developer.apple.com/documentation/exposurenotification/enexposureconfiguration/3586323-transmissionrisklevelvalues)** and 
* `ENExposureConfiguration`.`metadata`.**[`attenuationDurationThresholds`](https://developer.apple.com/documentation/exposurenotification/enexposureconfiguration/3586322-metadata)**

(bold below indicates these configuration parameters)
### Results
Results are returned via `ENExposureDetectionSummary` and `ENExposureInfo`. 

## Diagrams
### Summary of operation
![](https://docs-assets.developer.apple.com/published/a4c0b9f602/rendered2x-1589484033.png)

`totalRiskScore = transmissionRiskValue * durationRiskValue * daysSinceLastExposureRiskValue * attenuationRiskValue`

Though the formula’s range can be up to 4096, the framework limits totalRiskScore to the upper limit of `ENRiskScore`, which has a maxium value of 255.

* Transmission Risk: Transmission risk is intended to reflect the status of infection in the affected user and its effect on risk of transmission. The value is based on the affected user’s symptoms, when symptoms first appeared, level of diagnosis verification, or other determination from the app or a health authority.
* Duration: Cumulative duration of the exposure. The framework measures this value.
* Days: Days since the exposure incident. The framework measures this value.
* Attenuation: The attenuation (transmission power - RSSI) can vary during an exposure event. Attenuation values >0 are weighted by the duration at each risk level and averaged for the overall duration. The framework measures and calculates this value.

### Example
![](https://docs-assets.developer.apple.com/published/602d0084d1/rendered2x-1589308439.png)

## API details
- [`ENExposureConfiguration`](https://developer.apple.com/documentation/exposurenotification/enexposureconfiguration)
  - `ENExposureConfiguration`.**[`attenuationLevelValues`](https://developer.apple.com/documentation/exposurenotification/enexposureconfiguration/3586319-attenuationlevelvalues)**
  - `ENExposureConfiguration`.**[`daysSinceLastExposureLevelValues`](https://developer.apple.com/documentation/exposurenotification/enexposureconfiguration/3586320-dayssincelastexposurelevelvalues)**
  - `ENExposureConfiguration`.**[`durationLevelValues`](https://developer.apple.com/documentation/exposurenotification/enexposureconfiguration/3586321-durationlevelvalues)**
  - `ENExposureConfiguration`.**[`transmissionRiskLevelValues`](https://developer.apple.com/documentation/exposurenotification/enexposureconfiguration/3586323-transmissionrisklevelvalues)**
  - `ENExposureConfiguration`.`metadata`.**[`attenuationDurationThresholds`](https://developer.apple.com/documentation/exposurenotification/enexposureconfiguration/3586322-metadata)** (default value is `[50, 70]`)
- [`ENExposureInfo`](https://developer.apple.com/documentation/exposurenotification/enexposureinfo)
  - `ENExposureInfo`.[`attenuationDurations`](https://developer.apple.com/documentation/exposurenotification/enexposureinfo/3586325-attenuationdurations) An array of durations at certain radio signal attenuations (2 buckets, threshold 50dB)
  - `ENExposureInfo`.[`attenutationValue`](https://developer.apple.com/documentation/exposurenotification/enexposureinfo/3583712-attenuationvalue) The attenuation (transmission power - RSSI) can vary during an exposure event. _Attenuation values >0 are weighted by the duration at each risk level and averaged for the overall duration._ (this sentence is very confusing, and Google is much less precise on this)
  - `ENExposureInfo`.`metadata`.[`attenuationDurations`](https://developer.apple.com/documentation/exposurenotification/enexposureinfo/3586326-metadata) An array that contains the duration, in seconds, at certain attenuations, using an aggregated maximum exposures of 30 minutes. 
- [`ENExposureDetectionSummary`](https://developer.apple.com/documentation/exposurenotification/enexposuredetectionsummary) 
  - `ENExposureDetectionSummary`.[`attenuationDurations`](https://developer.apple.com/documentation/exposurenotification/enexposuredetectionsummary/3586985-attenuationdurations) (2 buckets, threshold 50dB)
  - `ENExposureDetectionSummary`.`metadata`.[`attenuationDurations`](https://developer.apple.com/documentation/exposurenotification/enexposuredetectionsummary/3586324-metadata) (3 buckets, configurable via two parameters in `metadata`.[`attenuationDurationThresholds`](https://developer.apple.com/documentation/exposurenotification/enexposureconfiguration/3586322-metadata))

## App-specific post-scoring
In addition to this, we need to understand what is done with `ENExposureDetectionSummary` and `ENExposureInfo` results.
