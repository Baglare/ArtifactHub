# Project instructions: ArtifactHub

Apply every matching rule below; nested guidance cannot relax root authority.
Inspect mapped files first and expand through actual dependencies.
Never commit or push source code unless the user explicitly requests it.

## Project map

- Artifact registry: `src/data`, `src/types/artifact.ts`, `src/lib/artifacts.ts`
- Routing and metadata: `src/app`
- Archive filtering: `src/components/artifacts`, `src/data/archiveFilters.ts`
- Forge series: `src/components/series`, `src/lib/series.ts`, `src/data/series.ts`
- Localization: `src/components/i18n`, `src/lib/i18n.ts`, `src/data/uiText.ts`, `src/data/pageText.ts`
- Theme and presentation: `src/components/layout`, `content`, `ui`, `visual`, `src/styles`, `src/lib/themes.ts`

## Validation and sensitive areas

- `npm run typecheck` is the targeted static check; registry relationships are checked by `validateArtifactRegistry`. Full Next.js build, browser and deployment acceptance require separate authorization.
- Preserve registry IDs/slugs/foreign references and localized text fallbacks. Claims about linked projects require current source evidence; biometric/voice data must not enter public assets.
- Non-goals: CMS, account/auth backend, live camera/audio demo. The archive is not proof of another project's runtime acceptance.

## Critical rules

- `locale-fallback-contract` (`src/components/i18n/**`, error): Preserve the existing TR/EN locale and localized text fallback contract across reusable content.
- `registry-source-of-truth` (`src/data/**`, error): Keep artifact/series/category/theme/status/focus content in existing registries with valid unique IDs/slugs and foreign references; do not duplicate content in route components.
- `source-backed-public-claims` (`src/data/**`, error): Preserve source-backed capability/limitation statements and distinguish planned extensions from implemented behavior; keep sensitive voice/biometric data out of public assets.
