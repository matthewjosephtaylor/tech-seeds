# Tech Seeds

Created by [Matt Taylor](https://github.com/matthewjosephtaylor). Credit—and blame—welcome.

Human-readable blueprints that a capable AI can turn into personal software. Transfer the product's useful decisions—not a dependency on its original author, source tree or hosted service.

| Seed | Grows into | Status |
| --- | --- | --- |
| [Exedra](exedra/README.md) | A personal social news/entertainment app prepared by a varied AI cast using cheap background inference | v0.2 reference specification; fresh reconstruction not yet verified |
| [Hands-Free Voice](hands-free-voice/README.md) | Talk to an agent while it works, filter by your voice and hear replies written for the ear | v0.1 reference specification; fresh reconstruction not yet verified |
| [Molecular Aquarium](molecular-aquarium/README.md) | A dark, interactive aquarium of molecular life | v0.1 seed with a [playable reference](https://matthewjosephtaylor.github.io/tech-seeds/molecular-aquarium/); fresh reconstruction not yet verified |

## Planting

Give a seed directory to your coding AI and ask it to build. Its README supplies the goal, owner choices and delivery criteria; the technical specification supplies defaults, records, algorithms and examples. Ordinary implementation decisions belong to the AI; sources, spending, recurring work and exposure belong to you. Your environment's permissions still govern.

Seeds are dated, curated specifications, not installers or autonomous authority. No telemetry, account with us or access to the originating installation is required. Implementations own their source/data and may evolve. Prove useful behavior through the actual application, not a checklist of promised features.

## Contributing another seed

Use `<name>/README.md` as the entrypoint. Include enough technical and creative material to build without private context; distinguish reference choices from essential behavior and unverified claims. Keep side effects auditable. Prefer a few dense files over a framework, registry or universal bootstrap script.

## Playable references

[Browse the demos](https://matthewjosephtaylor.github.io/tech-seeds/). One GitHub Pages site serves the `master` branch's `/docs` folder. Give each demo `docs/<seed-name>/index.html` and its own relative assets. Keep the creation seed at `<seed-name>/` in the repository, and link the two from their entry pages. Test the built app at the nested path before publishing. Commit only the intended public build, not private state or the development environment. No demo is required to plant a seed.

[MIT license](LICENSE). This repository is the home of the collection; individual app data and credentials do not belong here.
