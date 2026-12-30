# IPTV

IPTV апликација за Android TV и телефон (са Cast-ом), UX по узору на TiviMate Premium.
Репо: `ludwize/kravos-tv` (јаван). Пакет: `net.kravos.tv`. Грана: `main`.

## Правила рада
- Разговарај на српском, ћирилицом, екавицом, кратко и опуштено. Језик интерфејса задржи какав је у апликацији.
- Модел: ради на Sonnet-у. Планирање и тражење багова ради на Opus-у (subagent са `model: opus`). Ако не може, затражи да се модел пребаци.
- Репо је јаван: у фајлове, commit поруке и логове не уписуј ништа лично, ни кључеве ни лозинке.
- Ако се ово разликује од кода, важи код; јави разлику и исправи овај фајл.
- Пре испоруке провери build и екране на емулатору, па реци шта је проверено, а шта није.

## Одлуке о апликацији
- Прво српски канали, па Европа и Северна Америка; филтер по земљи као листа која се скролује.
- EPG, омиљени и бројеви канала, свој M3U линк, провера и уклањање мртвих стримова.

## Структура (`app/src/main/java/net/kravos/tv/`)
- `data/` `IptvOrg`, `M3u`, `Epg`, `Official`, `Health`, `Geo`, каталог
- `play/PlayerController`, `cast/Cast`
- `ui/screens/` екрани; `work/RefreshWorker`

## Build и издања
- Kotlin / Compose, minSdk 26, compileSdk и targetSdk 35. Build ради GitHub Actions (`.github/workflows/build.yml`); облачно окружење без приступа Google Maven-у не може да гради Android.
- **Сваки push на `main` прави ново издање** (release `build-N`, верзија `1.0.N`) које апликација сама нуди за ажурирање. За измене без издања користи `[skip ci]`.
- Потписивање: `signing/release.jks.enc` + secret `KP_SIGNING_PASS`. Не комитуј откључан keystore и не мењај кључ, јер ажурирање престаје да ради.
- Самоажурирање: `update/Updater.kt` чита `releases/latest`, па репо мора да остане јаван.
- APK се објављује и на грану `ci-logs/apk`.

## Тестирање
- Smoke тест иде на два емулатора: телефон (додиром) и Android TV (D-pad).
- Провера извора: `.github/probe/probe.py` + `probe.yml`.
- Лог неуспелог build-а: `ci-logs/build`.

## Уочено у репоу
- Нема README-а.
- У репо је упао `.github/probe/__pycache__/*.pyc`.
