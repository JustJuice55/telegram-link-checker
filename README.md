# Telegram Link Checker & Community Directory

Check what a public Telegram link actually opens. Browse a small, regularly checked directory of group chats.

[Community directory](#community-directory) · [Use the checker](#use-the-checker) · [GitHub Action](#check-a-list-in-github-actions) · [По-русски](README.ru.md)

Telegram can return **HTTP 200** for a generic contact page. A successful HTTP request alone does not show that a link still opens the group or channel described in your list.

This tool reads the public preview and reports what it finds. It needs Python 3.10+ and the standard library. No Telegram account, bot token or API key is required.

## Community directory

The first release covers jobs in Russia and Turkey, and education in Uzbekistan. Each entry has a direct Telegram link and a [TGDen](https://tgden.com/en/chats?utm_source=github&utm_medium=open_data&utm_campaign=telegram_community_map) catalog link with more details.

<!-- DIRECTORY:START -->

### Public community preview directory

Checked: **2026-12-21T12:57:20Z** (UTC). 35 listed communities from 36 distinct candidates.
Checks: community_preview=35, contact_only=1, bot_preview=0, inconclusive=0.

Only previews with member/subscriber evidence are listed. A fresh public preview is not an endorsement or verification of activity, safety, or geography.
Country and topic labels are TGDen's existing source filters. Counts below come from the observed Telegram preview.

#### Russia · Jobs (12)

| Community | Preview count | Public links |
| --- | ---: | --- |
| РАБОТА ВАХТА МОСКВА СПБ | 760,702 | [@vakansiit](https://t.me/vakansiit) · [TGDen card](https://tgden.com/en/chat/vakansiit?utm_source=github&utm_medium=open_data&utm_campaign=telegram_community_map) |
| РАБОТА \| ВАКАНСИИ | 303,271 | [@moskva_vakhta_udalennaya_rf](https://t.me/moskva_vakhta_udalennaya_rf) · [TGDen card](https://tgden.com/en/chat/moskva_vakhta_udalennaya_rf?utm_source=github&utm_medium=open_data&utm_campaign=telegram_community_map) |
| МОСКВА Работа \| Вакансии в Москве \| МО \| МСК \| | 287,519 | [@moskvan_rabota](https://t.me/moskvan_rabota) · [TGDen card](https://tgden.com/en/chat/moskvan_rabota?utm_source=github&utm_medium=open_data&utm_campaign=telegram_community_map) |
| MOSKVADA ISHLAR РАБОТА | 275,302 | [@maskva_tayanch1](https://t.me/maskva_tayanch1) · [TGDen card](https://tgden.com/en/chat/maskva_tayanch1?utm_source=github&utm_medium=open_data&utm_campaign=telegram_community_map) |
| Внимание Работа Элонлари | 258,549 | [@maskvadagi_tayanch](https://t.me/maskvadagi_tayanch) · [TGDen card](https://tgden.com/en/chat/maskvadagi_tayanch?utm_source=github&utm_medium=open_data&utm_campaign=telegram_community_map) |
| Работа Вакансии Новосибирск Красноярск | 233,262 | [@ekaterinburgev](https://t.me/ekaterinburgev) · [TGDen card](https://tgden.com/en/chat/ekaterinburgev?utm_source=github&utm_medium=open_data&utm_campaign=telegram_community_map) |
| Москва Работа \| TAYANCH MOSKVA | 219,036 | [@tayanchuyish](https://t.me/tayanchuyish) · [TGDen card](https://tgden.com/en/chat/tayanchuyish?utm_source=github&utm_medium=open_data&utm_campaign=telegram_community_map) |
| ДЕНЬ\-НОЧЬ РАБОТА, КВАРТИРА, МОСКВА\. | 200,000 | [@dennochishru](https://t.me/dennochishru) · [TGDen card](https://tgden.com/en/chat/dennochishru?utm_source=github&utm_medium=open_data&utm_campaign=telegram_community_map) |
| Мари про вакансии — инфобизнес | 189,670 | [@mari_vakansii](https://t.me/mari_vakansii) · [TGDen card](https://tgden.com/en/chat/mari_vakansii?utm_source=github&utm_medium=open_data&utm_campaign=telegram_community_map) |
| TAYANCH ISH \| МОСКВА РАБОТА 🔵 | 186,000 | [@rabota_tayanchuy](https://t.me/rabota_tayanchuy) · [TGDen card](https://tgden.com/en/chat/rabota_tayanchuy?utm_source=github&utm_medium=open_data&utm_campaign=telegram_community_map) |
| Зеленоград Работа \| Вакансии | 200,000 | [@zelenograd6](https://t.me/zelenograd6) · [TGDen card](https://tgden.com/en/chat/zelenograd6?utm_source=github&utm_medium=open_data&utm_campaign=telegram_community_map) |
| Работа в ОБЩЕПИТЕ | 178,055 | [@vakansiij](https://t.me/vakansiij) · [TGDen card](https://tgden.com/en/chat/vakansiij?utm_source=github&utm_medium=open_data&utm_campaign=telegram_community_map) |

#### Turkey · Jobs (12)

| Community | Preview count | Public links |
| --- | ---: | --- |
| Turkiyada ishlar 🇺🇿🇹🇷 | 55,000 | [@turkiyada_vakansiya](https://t.me/turkiyada_vakansiya) · [TGDen card](https://tgden.com/en/chat/turkiyada_vakansiya?utm_source=github&utm_medium=open_data&utm_campaign=telegram_community_map) |
| Turkiyada Ishlar \| O&\#x27;zbeklar uchun | 31,302 | [@turkiyau](https://t.me/turkiyau) · [TGDen card](https://tgden.com/en/chat/turkiyau?utm_source=github&utm_medium=open_data&utm_campaign=telegram_community_map) |
| 🇹🇷TURKIYADAGI 🇺🇿ÖZBEKLARGA🇺🇿ISH🤝 | 19,516 | [@turkiyadaa_ishlar](https://t.me/turkiyadaa_ishlar) · [TGDen card](https://tgden.com/en/chat/turkiyadaa_ishlar?utm_source=github&utm_medium=open_data&utm_campaign=telegram_community_map) |
| МЕРСИН ЧАТ \| ЖИЗНЬ•РАБОТА•ЗНАКОМСТВА | 14,028 | [@mersin_777](https://t.me/mersin_777) · [TGDen card](https://tgden.com/en/chat/mersin_777?utm_source=github&utm_medium=open_data&utm_campaign=telegram_community_map) |
| Стамбул работа | 6,775 | [@stambyl_rabota](https://t.me/stambyl_rabota) · [TGDen card](https://tgden.com/en/chat/stambyl_rabota?utm_source=github&utm_medium=open_data&utm_campaign=telegram_community_map) |
| Работа в Турции | 6,852 | [@rabota_inturkey](https://t.me/rabota_inturkey) · [TGDen card](https://tgden.com/en/chat/rabota_inturkey?utm_source=github&utm_medium=open_data&utm_campaign=telegram_community_map) |
| Анталья \| Турция \- Работа Вакансии | 5,986 | [@antalia_work](https://t.me/antalia_work) · [TGDen card](https://tgden.com/en/chat/antalia_work?utm_source=github&utm_medium=open_data&utm_campaign=telegram_community_map) |
| ТУРЦИЯ РАБОТА: ВАКАНСИИ И РЕЗЮМЕ | 5,647 | [@turkworks](https://t.me/turkworks) · [TGDen card](https://tgden.com/en/chat/turkworks?utm_source=github&utm_medium=open_data&utm_campaign=telegram_community_map) |
| Работа в Турции | 4,909 | [@job_in_tr](https://t.me/job_in_tr) · [TGDen card](https://tgden.com/en/chat/job_in_tr?utm_source=github&utm_medium=open_data&utm_campaign=telegram_community_map) |
| Услуги Работа Фетхие | 4,815 | [@rabota_fethie](https://t.me/rabota_fethie) · [TGDen card](https://tgden.com/en/chat/rabota_fethie?utm_source=github&utm_medium=open_data&utm_campaign=telegram_community_map) |
| Турция 🇹🇷 Стамбул \- Работа Услуги\. | 3,913 | [@istanbul_uslugi](https://t.me/istanbul_uslugi) · [TGDen card](https://tgden.com/en/chat/istanbul_uslugi?utm_source=github&utm_medium=open_data&utm_campaign=telegram_community_map) |
| Стамбул 🇹🇷 Работа, Услуги, Объявления | 3,888 | [@stambulrabota](https://t.me/stambulrabota) · [TGDen card](https://tgden.com/en/chat/stambulrabota?utm_source=github&utm_medium=open_data&utm_campaign=telegram_community_map) |

#### Uzbekistan · Education (11)

| Community | Preview count | Public links |
| --- | ---: | --- |
| INGLIZ QUIZ | 1,851 | [@ingiliztilidan](https://t.me/ingiliztilidan) · [TGDen card](https://tgden.com/en/chat/ingiliztilidan?utm_source=github&utm_medium=open_data&utm_campaign=telegram_community_map) |
| BIOLOGIYA \| KIMYO Quiz Testlar | 38,918 | [@biologiya_kimyo_quiz_testlari_uz](https://t.me/biologiya_kimyo_quiz_testlari_uz) · [TGDen card](https://tgden.com/en/chat/biologiya_kimyo_quiz_testlari_uz?utm_source=github&utm_medium=open_data&utm_campaign=telegram_community_map) |
| Ingliz tilidan testlar | 33,575 | [@ingilizga](https://t.me/ingilizga) · [TGDen card](https://tgden.com/en/chat/ingilizga?utm_source=github&utm_medium=open_data&utm_campaign=telegram_community_map) |
| INGLIZ TILIDAN QUIZ | 27,879 | [@ingiliz_quiz_testt](https://t.me/ingiliz_quiz_testt) · [TGDen card](https://tgden.com/en/chat/ingiliz_quiz_testt?utm_source=github&utm_medium=open_data&utm_campaign=telegram_community_map) |
| 🌱KIMYO BIOLOGIYA QUIZ TESTLAR 🌱 | 24,992 | [@kimyo_biologiya_quiz_testlaruzb](https://t.me/kimyo_biologiya_quiz_testlaruzb) · [TGDen card](https://tgden.com/en/chat/kimyo_biologiya_quiz_testlaruzb?utm_source=github&utm_medium=open_data&utm_campaign=telegram_community_map) |
| ЭЛИТНАЯ ШКОЛА\.РУССКИЙ ЯЗЫК \+ HD TV | 22,525 | [@e_maktab_rus_tili](https://t.me/e_maktab_rus_tili) · [TGDen card](https://tgden.com/en/chat/e_maktab_rus_tili?utm_source=github&utm_medium=open_data&utm_campaign=telegram_community_map) |
| Ingiliz tilidan \| Quiz testlar📘 | 18,599 | [@ingliztestlarr](https://t.me/ingliztestlarr) · [TGDen card](https://tgden.com/en/chat/ingliztestlarr?utm_source=github&utm_medium=open_data&utm_campaign=telegram_community_map) |
| BIOLOGIYA KIMYO QUIZ TESTLAR | 18,333 | [@kimyo_biologiyax](https://t.me/kimyo_biologiyax) · [TGDen card](https://tgden.com/en/chat/kimyo_biologiyax?utm_source=github&utm_medium=open_data&utm_campaign=telegram_community_map) |
| INGLIZ TILI \| Quiz Testlar | 16,274 | [@ingliz_sertifikat_testlar](https://t.me/ingliz_sertifikat_testlar) · [TGDen card](https://tgden.com/en/chat/ingliz_sertifikat_testlar?utm_source=github&utm_medium=open_data&utm_campaign=telegram_community_map) |
| INGLIZ QUIZ | 15,041 | [@ingliz_testi](https://t.me/ingliz_testi) · [TGDen card](https://tgden.com/en/chat/ingliz_testi?utm_source=github&utm_medium=open_data&utm_campaign=telegram_community_map) |
| Ingliz tili | 13,988 | [@ingliz_tili_testlarim](https://t.me/ingliz_tili_testlarim) · [TGDen card](https://tgden.com/en/chat/ingliz_tili_testlarim?utm_source=github&utm_medium=open_data&utm_campaign=telegram_community_map) |

Source: the [TGDen public API](https://tgden.com/api/v1/chats), three cohorts of at most 12 candidates; see [JSON data](data/communities.json) and [check audit](reports/directory-checks.json).

<!-- DIRECTORY:END -->

Download the [JSON snapshot](data/communities.json) or inspect the [preview check report](reports/directory-checks.json).

Country and topic come from TGDen catalog filters. They are useful starting points, not a manual verification of a group's location or subject. A public preview does not prove recent discussion, audience quality or safety.

## Use the checker

```bash
git clone https://github.com/JustJuice55/telegram-link-checker.git
cd telegram-link-checker

# Check public Telegram links in a local Markdown file.
python3 telegram_link_checker.py --file path/to/README.md \
  --json report.json --markdown report.md

# Check a public username directly.
python3 telegram_link_checker.py https://t.me/telegram
```

The checker deduplicates usernames and accepts public `t.me` / `telegram.me` links. It skips private invitation links. It checks at most 200 distinct links per run, with bounded requests and a signed User-Agent.

| Result | What it means |
| --- | --- |
| `community_preview` | The public preview shows a member or subscriber count. |
| `contact_only` | The page is a generic contact preview, without public community evidence. Review the link and its description. |
| `bot_preview` | The preview offers a Start Bot action. |
| `inconclusive` | A network error, challenge or unsupported page prevents a conclusion. |

`contact_only` does **not** mean deleted or banned. A username may have changed purpose. `inconclusive` does **not** mean unavailable. The checker reports evidence and never removes links from your files.

By default, a completed report does not fail your build over a contact-only result. Add `--fail-on-contact` when you want that result to require review in CI. Run `python3 telegram_link_checker.py --help` for options and exit behavior.

Exit codes: `0` completed checks, `1` contact-only review required by your policy, `2` input/report error, `3` inconclusive checks. Network uncertainty therefore remains visible to CI.

## Check a list in GitHub Actions

The reusable action writes a report to the run's step summary:

```yaml
name: Check Telegram links
on: [workflow_dispatch]
permissions:
  contents: read
jobs:
  check:
    runs-on: ubuntu-latest
    timeout-minutes: 8
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
      - uses: JustJuice55/telegram-link-checker@v1
        with:
          file: README.md
          fail-on-contact: 'false'
```

You choose when to run it and whether a contact-only result should fail the job. Review findings before changing a community list.

## Data and maintenance

The daily update workflow requests up to 12 candidates from each of three public TGDen API filters, then checks their public Telegram previews. Only candidates with community preview evidence enter the directory. The report records other observed results. If an API request or a preview check is inconclusive, the previous published snapshot is kept and the update run reports the failure.

The snapshot contains public usernames, titles, preview member/subscriber counts, country/topic filters, source links and check times. It contains no message text, personal profiles, private invitations or credentials. Displayed counts come from the Telegram preview at the time of the check.

Run the updater yourself:

```bash
python3 -m unittest discover -s tests -v
python3 scripts/update_directory.py
```

Source: [TGDen public API](https://tgden.com/en/api-docs). TGDen is a catalog and search engine for public Telegram. [API and MCP examples](https://github.com/JustJuice55/tgden-api) are maintained separately.

## Contribute

Found a wrong topic, changed username or a preview the checker misreads? Open an issue with the public URL, the check time and the observed result. Do not include private invitation hashes, personal messages or credentials.

Useful contributions include better preview fixtures, language support and reproducible parser fixes. Community additions go through the source catalog and preview checks.

## License

Code: [MIT](LICENSE). Snapshot: [data terms](DATA-LICENSE.md). Names and trademarks belong to their respective owners. Listing a group does not imply endorsement.
