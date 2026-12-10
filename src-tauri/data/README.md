# Bundled GT7 reference data

Compiled into the app by `src-tauri/src/catalog/`. Regenerate with
`scripts/build_gt7_data.py` (see the script header for the source repos).

| file | contents | source | licence |
|---|---|---|---|
| `gt7_cars.csv` | car code → "Maker Model 'YY" | [ddm999/gt7info](https://github.com/ddm999/gt7info) `_data/db/cars.csv` + `maker.csv` | MIT-0 |
| `gt7_tracks.json` | all 122 released layouts; reference racing line (x, z every ~20 m) where known | [jbhoorasingh/gt7-datalogger-track-data](https://github.com/jbhoorasingh/gt7-datalogger-track-data) `index.json` + `signatures.json` | CC0 (lines derived in part from [zetetos/gt-telemetry](https://github.com/zetetos/gt-telemetry), MIT) |

`src-tauri/src/catalog/testdata/captured_laps.json` holds four laps thinned
from [vthinsel/GT7Tracks](https://github.com/vthinsel/GT7Tracks) dumps (MIT),
used only by tests.

## SUGO International Racing Course (GT7 1.72)

- [Official Spec IV Part 1 announcement](https://www.gran-turismo.com/us/news/00_5741963.html): SUGO's official length is 3,586 m.
- Reference geometry: [CC0 GT7 Datalogger survey signature](https://github.com/jbhoorasingh/gt7-datalogger-track-data/blob/ef00055116d061fd41db4a3736b78035f1ec1064/signatures.json), official course ID `4bf61b`, downsampled upstream and rounded to metres like the other layouts. ApexNorth keeps the existing internal ID `sugo` and venue artwork key.
- Independent recognition fixture: [MIT zetetos/gt-telemetry SUGO lap](https://github.com/zetetos/gt-telemetry/blob/96007fc0a1f25ab4bcefe7007e4dca81166667a1/data/circuits/SugoInternationalRacingCourse.json). Its ordered X/Z coordinates were thinned to about 12 m intervals and rounded to centimetres for `src-tauri/src/catalog/testdata/sugo_zetetos_lap.json`; the accompanying licence is in `sugo_zetetos_license.txt`.
