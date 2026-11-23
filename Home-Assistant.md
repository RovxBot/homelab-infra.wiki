# Home Assistant

**Documentation approved for publication, 23 November 2026.** [Human compatibility PR #2200](https://github.com/RovxBot/homelab-infra/pull/2200) carries #2021's exact Home Assistant 2026.11.2 image update and remains open. Production/controller acceptance is not established by the local regression results below.

The integration still uses [nathanvdh/homeassistant-airtouch2plus at 6b0b5a90656dc13d68e6390ac6ba4989df6815fd](https://github.com/nathanvdh/homeassistant-airtouch2plus/tree/6b0b5a90656dc13d68e6390ac6ba4989df6815fd) and `airtouch2==0.8.7`, with the repository-owned reliability patch. Home Assistant 2026.11 no longer re-exports `UnitOfTemperature` or `PRECISION_WHOLE` from the climate module. The reviewed patch imports them, and `ATTR_TEMPERATURE`, from `homeassistant.const`.

Validation used the real 2026.11.2 Python package: 90 Python tests and 22 dashboard tests passed. This includes controller discovery/state mapping, command confirmation/timeouts, unavailable/reconnection behavior, timers, dashboard interactions and safe installation/rollback. A new regression checks the actual ClimateEntity/constant API.

The init-container installation marker incorporates the patch SHA256, so the changed reviewed patch is installed on an approved rollout. The upstream source revision, recognition of managed installations and failed-install rollback remain enforced. Unknown component installations are preserved.

Before accepting a deployment, review the exact compatibility PR head and CI, then perform a supervised controller check of on/off confirmation, temperature/mode control, disconnect/reconnect and armed timer expiry. Retain the previous image and matching patch for a GitOps rollback. No production deployment or physical AirTouch action was performed during the maintenance repair.
