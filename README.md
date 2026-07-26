# gearset-sf-pipeline

SFDX-format repo backing a Gearset CI/CD pipeline.

- **Target org:** CRMAnalytics developer edition (`arun_cfzm@humantiger.com`)
- **Flow:** feature branch → pull request → Gearset validates the PR → approval + merge to `main` → Gearset CI job deploys `main` to the org.
- Metadata lives under `force-app/main/default/` in source (SFDX) format.

Set up and documented on 2026-07-26. See `gearset-ci-setup.html` in the parent Learnings folder for the full step-by-step reference with screenshots.
