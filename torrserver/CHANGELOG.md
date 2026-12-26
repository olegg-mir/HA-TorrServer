## 153.0.0 - 2026-12-26

Based on upstream [TorrServer MatriX.153](https://github.com/YouROK/TorrServer/releases/tag/MatriX.153).

### Upstream release notes

### What's Changed
* Исправление бага с закрытием кэша торрента от watchTDir by @alexve1d-hash in https://github.com/YouROK/TorrServer/pull/1010
* chore(deps): bump cross-spawn from 7.0.6 to 7.1.2 in /web by @dependabot[bot] in https://github.com/YouROK/TorrServer/pull/1009
* waf: also match X-Lampa-Origin in the referer blocklist by @pavelpikta in https://github.com/YouROK/TorrServer/pull/1018
* Add direct Google Cast support to the web player by @uPagge in https://github.com/YouROK/TorrServer/pull/912
* chore(deps): bump github.com/go-openapi/swag/yamlutils from 0.25.4 to 0.27.1 in /server by @dependabot[bot] in https://github.com/YouROK/TorrServer/pull/1015
* chore(deps): bump semver from 5.7.2 to 5.7.3 in /web by @dependabot[bot] in https://github.com/YouROK/TorrServer/pull/1019
* chore(deps): bump github.com/go-openapi/swag/yamlutils from 0.25.4 to 0.27.1 in /server/mobile/torrserverkit by @dependabot[bot] in https://github.com/YouROK/TorrServer/pull/1016
* Add mDNS hostname and interface options by @DenisPryt in https://github.com/YouROK/TorrServer/pull/1017
* Add Movento as an external player by @apex-solutions-lab in https://github.com/YouROK/TorrServer/pull/1020
* chore(deps): bump axios from 1.20.0 to 1.21.0 in /web by @dependabot[bot] in https://github.com/YouROK/TorrServer/pull/1024
* chore(deps): bump axios from 1.21.0 to 1.22.0 in /web by @dependabot[bot] in https://github.com/YouROK/TorrServer/pull/1026
* fix(m3u): attach only audio and subtitle files as external tracks by @draarivpatel-ui in https://github.com/YouROK/TorrServer/pull/1025

### New Contributors
* @alexve1d-hash made their first contribution in https://github.com/YouROK/TorrServer/pull/1010
* @DenisPryt made their first contribution in https://github.com/YouROK/TorrServer/pull/1017
* @apex-solutions-lab made their first contribution in https://github.com/YouROK/TorrServer/pull/1020

**Full Changelog**: https://github.com/YouROK/TorrServer/compare/MatriX.152...MatriX.153


## 152.0.0 - 2026-12-07

Based on upstream [TorrServer MatriX.152](https://github.com/YouROK/TorrServer/releases/tag/MatriX.152).

### Upstream release notes

### What's Changed
* perf(torr): не перезаписывать «просмотрено» на каждом range-запросе by @LLlnak in https://github.com/YouROK/TorrServer/pull/988
* fix(settings): не терять settings.json после ошибки чтения, писать его атомарно by @LLlnak in https://github.com/YouROK/TorrServer/pull/989
* fix(server): чистить в каталоге кэша только папки с hex-хэшем by @LLlnak in https://github.com/YouROK/TorrServer/pull/990
* feat(web): add TrackTimecode option to settings dialog by @beermix in https://github.com/YouROK/TorrServer/pull/995
* fix(installtorrserverlinux): avoid pipefail SIGPIPE in Linux installer getSpecificRelease by @mvanhorn in https://github.com/YouROK/TorrServer/pull/998
* chore(deps): bump i18next from 20.6.1 to 26.3.4 in /web by @dependabot[bot] in https://github.com/YouROK/TorrServer/pull/997
* chore(deps): bump follow-redirects from 1.16.1 to 1.16.3 in /web by @dependabot[bot] in https://github.com/YouROK/TorrServer/pull/999
* fix(torr): accept 32-char base32 btih info hashes in API lookups by @draarivpatel-ui in https://github.com/YouROK/TorrServer/pull/1001
* chore(deps): bump body-parser from 1.20.6 to 1.20.9 in /web by @dependabot[bot] in https://github.com/YouROK/TorrServer/pull/1000
* chore(deps): bump jsonpath from 1.2.1 to 1.3.0 in /web by @dependabot[bot] in https://github.com/YouROK/TorrServer/pull/1005
* chore(deps): bump ajv from 6.12.6 to 6.15.0 in /web by @dependabot[bot] in https://github.com/YouROK/TorrServer/pull/1004
* chore(deps): bump minimatch from 3.1.2 to 3.1.5 in /web by @dependabot[bot] in https://github.com/YouROK/TorrServer/pull/1006
* fix(web): allow Range header in CORS preflight by @cash94 in https://github.com/YouROK/TorrServer/pull/1007

### New Contributors
* @beermix made their first contribution in https://github.com/YouROK/TorrServer/pull/995
* @draarivpatel-ui made their first contribution in https://github.com/YouROK/TorrServer/pull/1001
* @cash94 made their first contribution in https://github.com/YouROK/TorrServer/pull/1007

**Full Changelog**: https://github.com/YouROK/TorrServer/compare/MatriX.151...MatriX.152

### What's Changed
* perf(torr): не перезаписывать «просмотрено» на каждом range-запросе by @LLlnak in https://github.com/YouROK/TorrServer/pull/988
* fix(settings): не терять settings.json после ошибки чтения, писать его атомарно by @LLlnak in https://github.com/YouROK/TorrServer/pull/989
* fix(server): чистить в каталоге кэша только папки с hex-хэшем by @LLlnak in https://github.com/YouROK/TorrServer/pull/990
* feat(web): add TrackTimecode option to settings dialog by @beermix in https://github.com/YouROK/TorrServer/pull/995
* fix(installtorrserverlinux): avoid pipefail SIGPIPE in Linux installer getSpecificRelease by @mvanhorn in https://github.com/YouROK/TorrServer/pull/998
* chore(deps): bump i18next from 20.6.1 to 26.3.4 in /web by @dependabot[bot] in https://github.com/YouROK/TorrServer/pull/997
* chore(deps): bump follow-redirects from 1.16.1 to 1.16.3 in /web by @dependabot[bot] in https://github.com/YouROK/TorrServer/pull/999
* fix(torr): accept 32-char base32 btih info hashes in API lookups by @draarivpatel-ui in https://github.com/YouROK/TorrServer/pull/1001
* chore(deps): bump body-parser from 1.20.6 to 1.20.9 in /web by @dependabot[bot] in https://github.com/YouROK/TorrServer/pull/1000
* chore(deps): bump jsonpath from 1.2.1 to 1.3.0 in /web by @dependabot[bot] in https://github.com/YouROK/TorrServer/pull/1005
* chore(deps): bump ajv from 6.12.6 to 6.15.0 in /web by @dependabot[bot] in https://github.com/YouROK/TorrServer/pull/1004
* chore(deps): bump minimatch from 3.1.2 to 3.1.5 in /web by @dependabot[bot] in https://github.com/YouROK/TorrServer/pull/1006
* fix(web): allow Range header in CORS preflight by @cash94 in https://github.com/YouROK/TorrServer/pull/1007

### New Contributors
* @beermix made their first contribution in https://github.com/YouROK/TorrServer/pull/995
* @draarivpatel-ui made their first contribution in https://github.com/YouROK/TorrServer/pull/1001
* @cash94 made their first contribution in https://github.com/YouROK/TorrServer/pull/1007

**Full Changelog**: https://github.com/YouROK/TorrServer/compare/MatriX.151...MatriX.152


## 151.0.0 - 2026-11-22

Based on upstream [TorrServer MatriX.151](https://github.com/YouROK/TorrServer/releases/tag/MatriX.151).

### Upstream release notes

### What's Changed
* fix(web): miscellaneous fixes by @Drafteed in https://github.com/YouROK/TorrServer/pull/961
* fix(web): enable the embedded file player on mobile by @uPagge in https://github.com/YouROK/TorrServer/pull/969
* fix(web): show compact viewed marks in the play menu by @uPagge in https://github.com/YouROK/TorrServer/pull/970
* fix(web): keep the cache piece map canvas within browser limits by @VuzzyM in https://github.com/YouROK/TorrServer/pull/971
* fix(install): install the latest MatriX release by @pavelpikta in https://github.com/YouROK/TorrServer/pull/976
* fix(torr): прерывать чтение при отключении клиента, не падать при смене UseDisk by @LLlnak in https://github.com/YouROK/TorrServer/pull/982
* build(docker): без UPX, кэш модулей Go, ffmpeg до бинарника by @LLlnak in https://github.com/YouROK/TorrServer/pull/981
* feat(web): представление «Все файлы» в окне «Информация о торренте» by @alexeynl in https://github.com/YouROK/TorrServer/pull/966

### New Contributors
* @LLlnak made their first contribution in https://github.com/YouROK/TorrServer/pull/982

**Full Changelog**: https://github.com/YouROK/TorrServer/compare/MatriX.150...MatriX.151


## 150.0.0 - 2026-11-17

Based on upstream [TorrServer MatriX.150](https://github.com/YouROK/TorrServer/releases/tag/MatriX.150).

### Home Assistant packaging update

Switched from the fixed 1.0.0-MatriX.* prefix to upstream-based numeric app versions.
The upstream source is unchanged; its notes appear in the previous entry.

## 1.0.0-MatriX.150 - 2026-11-07

Based on upstream [TorrServer MatriX.150](https://github.com/YouROK/TorrServer/releases/tag/MatriX.150).

### Upstream release notes

### What's Changed
* fix(web): fix iOS PWA status bar blur and viewport layout by @Drafteed in https://github.com/YouROK/TorrServer/pull/959
* fix(web): fix PWA dialog outside-click handling by @Drafteed in https://github.com/YouROK/TorrServer/pull/960
* fix(gstreamer): stabilize HEVC HDR caps before MP4 muxing by @mvanhorn in https://github.com/YouROK/TorrServer/pull/958

### New Contributors
* @mvanhorn made their first contribution in https://github.com/YouROK/TorrServer/pull/958

**Full Changelog**: https://github.com/YouROK/TorrServer/compare/MatriX.149...MatriX.150


## 1.0.0-MatriX.149 - 2026-11-05

Based on upstream [TorrServer MatriX.149](https://github.com/YouROK/TorrServer/releases/tag/MatriX.149).

### Upstream release notes

### What's Changed
* chore(deps): bump fast-uri from 3.1.8 to 3.1.9 in /web by @dependabot[bot] in https://github.com/YouROK/TorrServer/pull/950
* feat(web): add search bar in web/pwa by @Drafteed in https://github.com/YouROK/TorrServer/pull/951
* fix(torznab): search a host saved without http:// like the test does by @jayhemnani9910 in https://github.com/YouROK/TorrServer/pull/952
* fix(gstreamer): keep a separate task per viewer session by @BL4DCP in https://github.com/YouROK/TorrServer/pull/954
* fix(torrstor): count allocated RAM piece buffers against the cache limit by @VuzzyM in https://github.com/YouROK/TorrServer/pull/955
* feat(web): optimize torrent list in web/pwa with lazy posters by @Drafteed in https://github.com/YouROK/TorrServer/pull/956
* fix(server): disable Multipath TCP to mitigate CVE-2026-98432 by @filimonic in https://github.com/YouROK/TorrServer/pull/957
* (fix) Не использовать responsive reader для внешних субтитров by @alexeynl in https://github.com/YouROK/TorrServer/pull/924

### New Contributors
* @BL4DCP made their first contribution in https://github.com/YouROK/TorrServer/pull/954

**Full Changelog**: https://github.com/YouROK/TorrServer/compare/MatriX.148...MatriX.149


## 1.0.0-MatriX.148 - 2026-11-01

Based on upstream [TorrServer MatriX.148](https://github.com/YouROK/TorrServer/releases/tag/MatriX.148).

### Upstream release notes

### What's Changed
* fix(waf): match referer rules for an IPv6 address written in any form by @jayhemnani9910 in https://github.com/YouROK/TorrServer/pull/946
* fix(torznab): write result sizes as KiB, MiB, GiB by @jayhemnani9910 in https://github.com/YouROK/TorrServer/pull/947


**Full Changelog**: https://github.com/YouROK/TorrServer/compare/MatriX.147.2...MatriX.148


## 1.0.0-MatriX.147.2 - 2026-10-29

Based on upstream [TorrServer MatriX.147.2](https://github.com/YouROK/TorrServer/releases/tag/MatriX.147.2).

### Upstream release notes

### What's Changed
* fix(api): restart DLNA, Bonjour and rutor after resetting settings to defaults by @jayhemnani9910 in https://github.com/YouROK/TorrServer/pull/934
* fix(m3u): attach external tracks only when they carry the whole video name by @jayhemnani9910 in https://github.com/YouROK/TorrServer/pull/935
* fix(subs): match the video name only up to a word boundary by @jayhemnani9910 in https://github.com/YouROK/TorrServer/pull/937
* fix(torrfs): tell torrents with the same title apart in WebDAV and FUSE by @jayhemnani9910 in https://github.com/YouROK/TorrServer/pull/933
* fix(m3u): derive the playlist ETag from its content by @jayhemnani9910 in https://github.com/YouROK/TorrServer/pull/938
* fix(waf): read link-local IPv6 clients with a zone by @jayhemnani9910 in https://github.com/YouROK/TorrServer/pull/944
* fix(waf): match referer rules for IDN hosts in punycode by @jayhemnani9910 in https://github.com/YouROK/TorrServer/pull/943
* fix(api): reject a settings set request without sets by @jayhemnani9910 in https://github.com/YouROK/TorrServer/pull/942
* fix(api): answer a malformed hash with not found instead of a panic by @jayhemnani9910 in https://github.com/YouROK/TorrServer/pull/941


**Full Changelog**: https://github.com/YouROK/TorrServer/compare/MatriX.147.1...MatriX.147.2


## 1.0.0-MatriX.147.1 - 2026-10-24

Based on upstream [TorrServer MatriX.147.1](https://github.com/YouROK/TorrServer/releases/tag/MatriX.147.1).

### Upstream release notes

### What's Changed
* chore(deps): bump follow-redirects from 1.16.0 to 1.16.1 in /web by @dependabot[bot] in https://github.com/YouROK/TorrServer/pull/930
* fix(api): keep query values with a literal % when decoding them again by @jayhemnani9910 in https://github.com/YouROK/TorrServer/pull/928
* fix(subs): map every Windows-1251 byte, not only Russian letters by @jayhemnani9910 in https://github.com/YouROK/TorrServer/pull/923


**Full Changelog**: https://github.com/YouROK/TorrServer/compare/MatriX.147...MatriX.147.1


## 1.0.0-MatriX.147 - 2026-10-17

Based on upstream [TorrServer MatriX.147](https://github.com/YouROK/TorrServer/releases/tag/MatriX.147).

### Upstream release notes

### What's Changed
* External subtitles support by @alexeynl in https://github.com/YouROK/TorrServer/pull/911
* Torznab: fix API URL handling and add User-Agent header by @VuzzyM in https://github.com/YouROK/TorrServer/pull/919
* docs: update Torznab configuration documentation and UI hints by @pavelpikta in https://github.com/YouROK/TorrServer/pull/920
* docs: update README documentation by @pavelpikta in https://github.com/YouROK/TorrServer/pull/921
* fix(utils): sort "Episode 1" before "Episode 10" in file lists by @jayhemnani9910 in https://github.com/YouROK/TorrServer/pull/913
* fix(m3u): number merged all.m3u files the way /stream does by @jayhemnani9910 in https://github.com/YouROK/TorrServer/pull/914

### New Contributors
* @alexeynl made their first contribution in https://github.com/YouROK/TorrServer/pull/911
* @jayhemnani9910 made their first contribution in https://github.com/YouROK/TorrServer/pull/913

**Full Changelog**: https://github.com/YouROK/TorrServer/compare/MatriX.146.2...MatriX.147


## 1.0.0-MatriX.146.2 - 2026-10-16

Based on upstream [TorrServer MatriX.146.2](https://github.com/YouROK/TorrServer/releases/tag/MatriX.146.2).

### Upstream release notes

### What's Changed
* feat(gst): add VAAPI hardware encoder backend by @Whishp in https://github.com/YouROK/TorrServer/pull/915

### New Contributors
* @Whishp made their first contribution in https://github.com/YouROK/TorrServer/pull/915

**Full Changelog**: https://github.com/YouROK/TorrServer/compare/MatriX.146.1...MatriX.146.2


## 1.0.0-MatriX.146.1 - 2026-10-12

Based on upstream [TorrServer MatriX.146.1](https://github.com/YouROK/TorrServer/releases/tag/MatriX.146.1).

### Upstream release notes

### What's Changed
* chore(deps): bump proxy-addr from 2.0.7 to 2.0.8 in /web by @dependabot[bot] in https://github.com/YouROK/TorrServer/pull/905
* chore(deps): bump pbkdf2 from 3.1.3 to 3.1.7 in /web by @dependabot[bot] in https://github.com/YouROK/TorrServer/pull/904
* chore(deps): bump compression from 1.7.5 to 1.8.2 in /web by @dependabot[bot] in https://github.com/YouROK/TorrServer/pull/903
* chore(deps): bump source-map-js from 1.2.1 to 1.2.2 in /web by @dependabot[bot] in https://github.com/YouROK/TorrServer/pull/901
* chore(deps): bump axios from 1.18.0 to 1.20.0 in /web by @dependabot[bot] in https://github.com/YouROK/TorrServer/pull/902
* chore(deps): bump brace-expansion from 1.1.18 to 1.1.21 in /web by @dependabot[bot] in https://github.com/YouROK/TorrServer/pull/907
* chore(deps): bump fast-uri from 3.1.7 to 3.1.8 in /web by @dependabot[bot] in https://github.com/YouROK/TorrServer/pull/906
* fix(web): revalidate index.html so upgrades show the new web UI by @lieranderl in https://github.com/YouROK/TorrServer/pull/908
* fix(torr): stop concurrent stream requests racing on torrent state by @lieranderl in https://github.com/YouROK/TorrServer/pull/909
* Fixed passing command line arguments to docker by @mu-zeta in https://github.com/YouROK/TorrServer/pull/910

### New Contributors
* @mu-zeta made their first contribution in https://github.com/YouROK/TorrServer/pull/910

**Full Changelog**: https://github.com/YouROK/TorrServer/compare/MatriX.146...MatriX.146.1


## 1.0.0-MatriX.146 - 2026-10-09

Based on upstream [TorrServer MatriX.146](https://github.com/YouROK/TorrServer/releases/tag/MatriX.146).

### Upstream release notes

### What's Changed
* feat(ssl): manage the HTTPS certificate from the web UI without a restart by @lieranderl in https://github.com/YouROK/TorrServer/pull/899
* perf: buffer HTTP stream reads to reduce client-lock contention by @vladikshkwok in https://github.com/YouROK/TorrServer/pull/900

### New Contributors
* @vladikshkwok made their first contribution in https://github.com/YouROK/TorrServer/pull/900

**Full Changelog**: https://github.com/YouROK/TorrServer/compare/MatriX.145.2...MatriX.146


## 1.0.0-MatriX.145.2 - 2026-10-06

Based on upstream [TorrServer MatriX.145.2](https://github.com/YouROK/TorrServer/releases/tag/MatriX.145.2).

### Upstream release notes

### What's Changed
* fix(ssl): never replace user-supplied certs, tighten generated key perms by @lieranderl in https://github.com/YouROK/TorrServer/pull/884
* fix: find Entware root CA certificates for outgoing HTTPS by @lieranderl in https://github.com/YouROK/TorrServer/pull/890
* test(rutor): skip parse tests when rutor.ls is missing by @lieranderl in https://github.com/YouROK/TorrServer/pull/893
* test(trackers): fix data race in refresh tests by @lieranderl in https://github.com/YouROK/TorrServer/pull/894
* feat(ssl): cert hot reload, managed servers, strict --force-https, --http-media, --https-only by @lieranderl in https://github.com/YouROK/TorrServer/pull/885
* fix(torr): stop the nil dereference when settings reconnect the client by @ManSio in https://github.com/YouROK/TorrServer/pull/896

### New Contributors
* @ManSio made their first contribution in https://github.com/YouROK/TorrServer/pull/896

**Full Changelog**: https://github.com/YouROK/TorrServer/compare/MatriX.145.1...MatriX.145.2


## 1.0.0-MatriX.145.1 - 2026-10-01

Based on upstream [TorrServer MatriX.145.1](https://github.com/YouROK/TorrServer/releases/tag/MatriX.145.1).

### Upstream release notes

### What's Changed
* fix: send a User-Agent when checking poster images by @uPagge in https://github.com/YouROK/TorrServer/pull/882
* fix: retry BT client connect after settings save by @uPagge in https://github.com/YouROK/TorrServer/pull/883
* fix(macos): plist file update process by @pavelpikta in https://github.com/YouROK/TorrServer/pull/874
* refactor: image URL validation by @pavelpikta in https://github.com/YouROK/TorrServer/pull/871
* gstreamer: re-encode AAC profiles browsers cannot play (Main, SSR, LTP) by @lieranderl in https://github.com/YouROK/TorrServer/pull/879
* fix(torrstor): evict partially downloaded pieces last by @LuckyRu in https://github.com/YouROK/TorrServer/pull/875
* fix(torrstor): never park a reader while a read is in flight by @LuckyRu in https://github.com/YouROK/TorrServer/pull/876

### New Contributors
* @uPagge made their first contribution in https://github.com/YouROK/TorrServer/pull/882
* @LuckyRu made their first contribution in https://github.com/YouROK/TorrServer/pull/875

**Full Changelog**: https://github.com/YouROK/TorrServer/compare/MatriX.145...MatriX.145.1


## 1.0.0-MatriX.145 - 2026-09-22

Based on upstream [TorrServer MatriX.145](https://github.com/YouROK/TorrServer/releases/tag/MatriX.145).

### Upstream release notes

### What's Changed
* feat(web): add one-click VLC action to single-file torrent cards by @SHAREN in https://github.com/YouROK/TorrServer/pull/815
* Add AppImage support for Linux amd64, arm64 and arm7 by @VuzzyM in https://github.com/YouROK/TorrServer/pull/838
* feat: manual categories for torznab by @DrachenClon22 in https://github.com/YouROK/TorrServer/pull/841
* Update Romanian translations by @VuzzyM in https://github.com/YouROK/TorrServer/pull/846
* Return a JSON body when /torrents rejects a request by @nfvelten in https://github.com/YouROK/TorrServer/pull/848
* feat(torznab): add Prowlarr indexer tracker support by @VuzzyM in https://github.com/YouROK/TorrServer/pull/850
* fix(web): SettingsDialog to support 'textarea' type input by @pavelpikta in https://github.com/YouROK/TorrServer/pull/849
* feat: add native MCP server for AI agents by @pavelpikta in https://github.com/YouROK/TorrServer/pull/840
* chore(Dockerfile): update Go version from 1.27.0 to 1.27.1 by @pavelpikta in https://github.com/YouROK/TorrServer/pull/855
* feat: update TrackersListURL handling by @pavelpikta in https://github.com/YouROK/TorrServer/pull/856
* chore(deps): update go-ffprobe dependency to v2.3.0 by @pavelpikta in https://github.com/YouROK/TorrServer/pull/857
* feat(waf): add HTTP access WAF with settings UI and API by @pavelpikta in https://github.com/YouROK/TorrServer/pull/847
* chore(deps): bump fast-uri from 3.1.5 to 3.1.7 in /web by @dependabot[bot] in https://github.com/YouROK/TorrServer/pull/853
* feat(server): add builds for iOS XCFramework by @pavelpikta in https://github.com/YouROK/TorrServer/pull/858
* chore(deps): bump js-yaml from 3.15.1 to 3.15.2 in /web by @dependabot[bot] in https://github.com/YouROK/TorrServer/pull/863
* mute LPD excessive logging by @tsynik
* feat: add MergeAllM3U setting to merge all torrent playlists into a single all.m3u by @VuzzyM in https://github.com/YouROK/TorrServer/pull/867
* fix (go-ffprobe):  parse Chapters by @tsynik
* fix (server): ffprobe binary path setup  by @tsynik
* feature (server): add json errors output to /stream and /ffp endpoints by @tsynik

### New Contributors
* @SHAREN made their first contribution in https://github.com/YouROK/TorrServer/pull/815
* @DrachenClon22 made their first contribution in https://github.com/YouROK/TorrServer/pull/841
* @nfvelten made their first contribution in https://github.com/YouROK/TorrServer/pull/848

**Full Changelog**: https://github.com/YouROK/TorrServer/compare/MatriX.144...MatriX.145

### Home Assistant packaging changes

- Switched from the unmodified upstream container to an automatically built Home Assistant image based on TorrServer MatriX.145.
- Ported the Home Assistant compatibility changes from `aatrubilin/hassio-torrserver` as small patches instead of copied source files.
- Added `M3U_CUSTOM_HOST` support.
- Added Ingress-oriented search, playlist and poster URL fixes.
- Added Home Assistant Configuration options for HTTP authentication, Telegram, SSL, proxy, custom M3U host and web access logs.
- Added automatic multi-architecture GHCR builds for `amd64` and `arm64`.

