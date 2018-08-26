# Command line options

## Daisy
There are multiple shortcuts in Daisy to enable fast switching between important directories and correct startup of certain programs without the need to memorize different options and paths.

### Directories
| Command | Environment variable | Path | Status |
| --- | --- | --- | --- |
| cdwa | $WORKAREA | [Work area](Paths#work-area) | |
| cdw  | | | |
| cds  | $DAISYSIM | | |
| cdo  | $DAISYSIM/ocean/ | | |
| cdm  | $USERAREA/m/ | | |
| cdr  | $DAISYSIM/results/ | | |
| cdp  | $PROJAREA | [Project area](Paths#project-area) | |
| cde  | | | 'cd `cdp wa \!*`' Not used now |
| cdv  | | | 'cd `cdp pv \!*`' Not used now |
| cds  | | | 'cd `cdp s \!*`' Not used now |

### Cadence Virtuoso
| Command | Database | Command run |
| --- | --- | --- |
| cad | cds | ``cdwa; icfb -nosplash -log $CDS_LOG_PATH/CDS.$USER.`date '+20%y%m%d'`.$HOST.log&`` |
| cad | oa (not cds) | ``cdwa; virtuoso -log $CDS_LOG_PATH/CDS.$USER.`date '+20%y%m%d'`.$HOST.log&`` |
| cadr | cds | ``cdwa; icfb -nograph -log $CDS_LOG_PATH/CDS.$USER.`date ' +20%y%m%d%h%s'`.$HOST-ocean.log -replay \!* `` |
| cadr | oa (not cds) | ``cdwa; virtuoso -nograph -log $CDS_LOG_PATH/CDS.$USER.`date '+20%y%m%d%h%s'`.$HOST-ocean.log -replay \!* `` |

