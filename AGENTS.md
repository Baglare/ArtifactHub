# Project instructions: ArtifactHub

Görevle ilgili kaynaklardan başla, mevcut mimariyi ve kullanıcı değişikliklerini koru.
Yalnız hızlı, yerel ve hedefli doğrulama yap; çalıştırılmayan kontrolleri belirt.
Commit, push ve pull request işlemlerini uygun yerlerde kendi takdirinle yap; deployment ve uzak servis mutasyonu için sor.
İş bitince (PR birleşti ya da iptal edildi) açtığın worktree'yi ve dalı aynı oturumda temizle; birleşmiş dal GitHub'da da silinir.

## Avenox V3 kapsamı

Bu çalışma alanında `C:\AvenoxBrain\AGENTS.md` içindeki Avenox V3 hafıza protokolünü uygula. İlgili proje bilgisini seçici oku; önemli karar, doğrulanmış gelişme ve anlamlı iş sonucunu V3 note-read/note-edit veya note-create ve receipt yoluyla ek onay istemeden kaydet. Küçük işlemler için kayıt üretme; sırları kaydetme.

## Project map

- Artifact registry: `src/data`, `src/types/artifact.ts`, `src/lib/artifacts.ts`
- Routing and metadata: `src/app`
- Archive filtering: `src/components/artifacts`, `src/data/archiveFilters.ts`
- Forge series: `src/components/series`, `src/lib/series.ts`, `src/data/series.ts`
- Localization: `src/components/i18n`, `src/lib/i18n.ts`, `src/data/uiText.ts`, `src/data/pageText.ts`
- Theme and presentation: `src/components/layout`, `content`, `ui`, `visual`, `src/styles`, `src/lib/themes.ts`

## Validation and sensitive areas

- `npm run typecheck` is the targeted static check; registry relationships are checked by `validateArtifactRegistry`. Full Next.js build, browser and deployment acceptance require separate authorization.
- Claims about linked projects require current source evidence.
- Non-goals: CMS, account/auth backend, live camera/audio demo. The archive is not proof of another project's runtime acceptance.

## Critical rules

- `locale-fallback-contract` (`src/components/i18n/**`, error): Preserve the existing TR/EN locale and localized text fallback contract across reusable content.
- `registry-source-of-truth` (`src/data/**`, error): Keep artifact/series/category/theme/status/focus content in existing registries with valid unique IDs/slugs and foreign references; do not duplicate content in route components.
- `source-backed-public-claims` (`src/data/**`, error): Preserve source-backed capability/limitation statements and distinguish planned extensions from implemented behavior; keep sensitive voice/biometric data out of public assets.
