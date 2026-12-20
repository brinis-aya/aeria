# Contributing to Aeria

Thanks for taking the time to help. Aeria is split into seven repositories; this one holds the overview, the
architecture and the one-command platform (`docker-compose.yml`) that builds every module from GitHub.

## Where does my change go?

| The change is about… | Open it in |
|---|---|
| sensors, MQTT, ingestion | [aeria-iot-sensors](https://github.com/brinis-aya/aeria-iot-sensors) |
| open-data download, cleaning, warehouse | [aeria-data-pipeline](https://github.com/brinis-aya/aeria-data-pipeline) |
| the forecast model or its API | [aeria-forecast](https://github.com/brinis-aya/aeria-forecast) |
| sensor fleet, technicians, maintenance | [aeria-backoffice](https://github.com/brinis-aya/aeria-backoffice) |
| risk analysis, audit, Wazuh rules | [aeria-security](https://github.com/brinis-aya/aeria-security) |
| the public dashboard | [aeria-dashboard](https://github.com/brinis-aya/aeria-dashboard) |
| the Flutter app | [aeria-mobile](https://github.com/brinis-aya/aeria-mobile) |
| `docker compose`, the integration CI, the architecture, the overview | **this repository** |

If you are not sure, open the issue here and it will be moved.

## Run it locally

```bash
git clone https://github.com/brinis-aya/aeria.git && cd aeria
docker compose up --build
```

Docker Desktop needs about 4 GB of free RAM and ports 1883, 8081, 8083 and 8084. Each module's README also
has a quick-test section that runs that module alone.

## Making a change

1. Fork the repository and create a branch from `main`.
2. Keep the change small and focused: one pull request, one idea.
3. Run the tests of the module you touched (see its README). For this repository, `docker compose up --build`
   must still start every service.
4. If the architecture changes, regenerate the figure with `python scripts/architecture.py`.
5. Open a pull request and fill in the template. The CI must be green before it is merged.

## Style

- READMEs are in English; the reports (`docs/rapport.md`) are in French.
- Commit messages: a short sentence in the imperative or descriptive form, saying what changed and why.
- Never commit secrets, `.env` files or build output.

## Security issues

Please do not open a public issue for a vulnerability. Contact the author through
the [GitHub profile](https://github.com/brinis-aya) instead.

## Licence

By contributing you agree that your work is published under the [MIT licence](LICENSE).
