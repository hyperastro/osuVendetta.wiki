## Dataset Curation

The dataset we use to Train our AI model has ~650k replays if without this huge number of replays the AI model might not be able to efficiently learn pattern present within different types of cheats. To curate a dataset this large a couple different replay sources where used.

* Community provided replays (submitted on osu!vendetta discord)
* kaggle osu! replay dataset
* o!rdr replays (provided by MasterIO)
* r/osureport 

**Downloaded from private servers**

* Fuquila
* Kawata
* nolimits.dev


## How to categorize replays
After curating all these replays they have to be sorted even if they claim to be cheated, as maximizing replay miss categorization (noise) is extremely important. 

**currently osu!Vendetta only detects ~3 cheats types**

* Relax
* Time-warp
* Auto (not officially supported but gets flagged as relax)
(more cheat detection support will be added in the future)

for most of the dataset a custom program using the [circleguard](https://github.com/circleguard/circleguard/tree/master) library is used to categorize replays into different categories. After a small dataset should be made with hand-reviewed replays which are really hard to identify this smaller dataset will be later used to fine-tune the model

After all the replays are sorted they have to be parsed into the correct format. after the Replays have been parsed we can augment our dataset by mirroring them or rotating the playfield of the replay but as mentioned in [Model Architecture, hyper‐parameters, Training Method, etc..](https://github.com/hyperastro/osuVendetta/wiki/Model-Architecture,-hyper%E2%80%90parameters,-Training-Method,-etc..) A high synthetic data ratio creates a low quality dataset where the model will struggle to generalize the ratio to real to synthetic should be 2:1 (real:synthetic) to avoid the generalization issues.


