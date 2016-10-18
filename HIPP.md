# Hudson Jobs

## Ref Tag Builds

* `BuildRelease`: Build a referenced tagged release (b1, b2, ...) and deploy the artifacts


## Nightly Snapshot

* `SmartHomeDistribution-Nightly`: Check the repo iteratively the repo and build on changes
* `SmartHomeDistributionPublishNightly`: Triggered if the above job succeeds


## "Stable" Snapshot

* `SmartHomeDistribution-Stable`: Triggered automatically
* `SmartHomeDistributionPublishStable`: Triggered if the above job succeeds


## Outdated: Nightly 0.8.x Snapshot

* `SmartHomeDistribution-Nightly-0.8.x`
* `SmartHomeDistributionPublishNightly-0.8.x`: Triggered if the above job succeeds


## Publish a release

* `SmartHomeDistributionPublishRelease`