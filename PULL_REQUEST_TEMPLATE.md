## Summary

## Repo(s) touched

## Verification
- [ ] `./gradlew testDebugUnitTest` (affected module)
- [ ] `./gradlew assembleDebug` (camera-ui, composite build)
- [ ] On-device (if behaviour changed): HAL dump + `scripts/capture-logcat.sh` attached

## Honesty check
- [ ] No HAL capability is claimed without a runtime probe or logcat evidence.
- [ ] Limitations updated in `docs/PORTING-STATUS.md` / feature matrix if applicable.
