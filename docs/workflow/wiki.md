# User wiki

The user knowledge base is the GitHub Wiki of the root repository:

- Web: <https://github.com/TRAC-Erzurum/trac-portal/wiki>
- Git: `https://github.com/TRAC-Erzurum/trac-portal.wiki.git`, branch `master`. A wiki has no PR flow.

It is written in Turkish for portal users and describes the **released** version.

Pages:

- `Home`: intro, feature map, getting started.
- One page per feature.
- `Nasıl-Yapılır`: task index.
- `Sorun-Giderme`: troubleshooting.
- `Yenilikler`: per-release notes, newest first.
- `_Sidebar`, `_Footer`.

## Rules

1. **Every PR that changes user-visible behaviour or permissions has a "Wiki" section** in its description: the affected wiki pages and the draft Turkish text, or "none".
2. **Whichever agent cuts a release tag updates the wiki in the same job,** before reporting the release done:
   - apply the "Wiki" sections of all PRs merged since the previous tag;
   - add a `Yenilikler` entry for the new version (short, plain bullet points);
   - keep `Nasıl-Yapılır` and `_Sidebar` in sync;
   - push to the wiki `master` branch.

## Feature page structure

1. Intro.
2. `## Erişim`: table with the columns Ziyaretçi | Misafir | Gönüllü | Üye | Yönetici | Başkan, using ✅/➖ and footnotes.
3. `## İşlemler`: table linking to one `###` section per task. Each section starts with "**Yetkili roller:** …" and puts the steps in `<details><summary>Adımlar</summary>`.
4. Short FAQ.
5. "**İlgili sayfalar:**".

Terms:

- "şube lideri": Yönetici or Başkan of the branch; Genel Merkez leaders count as leaders in every branch.
- "çevrim yetkilisi".
- "afet yöneticisi".

## Writing rules

- Formal and natural Turkish. Address the reader as "siz". Follow TDK spelling and punctuation. No slogans or marketing tone.
- "çevrim", never "net". "ödül" or "sertifika", never "diploma". "Logbook" stays untranslated.
- UI labels in bold, exactly as in the UI.
- Describe only what users can actually do (where UI and API differ, the stricter one). Never describe features that do not exist.
- No super admin features. No security topics.
- Emoji only where useful, never in headings.
- Diagrams only when they really help a task. Mermaid labels must not contain `>`, `<` or `&`.

## Images

- Take screenshots from a throwaway local environment with fake data only.
- Blur every name and call sign, even fake ones: a made-up call sign may later be issued to a real person.
- Store images under `images/<page>/` in the wiki repository.
