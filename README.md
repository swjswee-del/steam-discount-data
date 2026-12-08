# 스팀 할인·판매 반응 데이터

2019년 1월 ~ 2026년 10월의 스팀 게임 가격 이력, 월별 리뷰 수, 할인 행사 달력을 공개 출처에서 수집해 정리한 데이터입니다. 수업 과제 분석용입니다.

| 파일 | 내용 |
|---|---|
| steam_price_panel_expanded.csv | 게임-월 단위 데이터 (월별 리뷰 수, 할인 일수·할인율, 할인 유형별 일수, 누적 할인 월수 등) |
| games_expanded.csv | 게임 200개 정보 (출시일, 장르, 가격 등) |
| steam_event_calendar.csv | 스팀 할인 행사 달력과 날짜 출처 |

원본 데이터의 권리는 각 제공처(Valve/Steam, SteamSpy, IsThereAnyDeal 등)에 있습니다.

## 1. API (게임·가격·리뷰 데이터)

| 데이터 | 출처 | 호출 주소 | 용도 |
|---|---|---|---|
| 게임 후보 목록 | [SteamSpy API](https://steamspy.com/api.php) | `steamspy.com/api.php?request=genre&genre=…`, `request=tag&tag=…`, `request=top100forever` | 장르·태그별 후보 게임 수집 (후보 561개 → 200개 선정) |
| 게임 상세 정보 | [Steam Store API](https://store.steampowered.com/api/appdetails?appids=730) | `store.steampowered.com/api/appdetails?appids={appid}&cc=us&l=english` | 출시일, 장르, 가격(USD), 인디 여부, 판매 가능 여부 확인 |
| 월별 리뷰 수 | [Steam 리뷰 히스토그램](https://store.steampowered.com/appreviewhistogram/730?l=english) | `store.steampowered.com/appreviewhistogram/{appid}?l=english` | 월별 추천·비추천 수 → 판매량 대리지표 |
| 게임 ID 매칭 | [IsThereAnyDeal API](https://docs.isthereanydeal.com/) | `api.isthereanydeal.com/games/lookup/v1?appid={appid}` | 스팀 appid → ITAD 게임 ID 변환 |
| 가격 이력 | [IsThereAnyDeal API](https://docs.isthereanydeal.com/) | `api.isthereanydeal.com/games/history/v2?id={itad_id}` | 스팀 스토어(미국) 가격 변동 일자·할인율 (API 키 필요) |

## 2. 스팀 행사 달력 출처

- 공식: [Steam 파트너 문서 — Upcoming Events](https://partner.steamgames.com/doc/marketing/upcoming_events) (Valve가 게임사에 공개하는 행사 일정)
- 공식 일정이 남아 있지 않은 과거 행사는 게임 언론·일정 정리 사이트 기사로 날짜를 확인했다. 행사마다 출처 1~2개를 기록하고 신뢰도(high/medium/low)를 매겼다.
- 할인 행사 111건(계절 세일 32, 테마 행사 79), 비할인 행사(Next Fest 등) 14건. 신뢰도: high 84건, medium 26건, low 1건
- 제외: 수상 기념 할인 등 불규칙 행사

### 2.1 출처 사이트별 인용 횟수 (할인 행사, 1·2차 출처 합계)

| 사이트 | 인용 |
|---|---|
| fullcleared.com | 48 |
| gamingonlinux.com | 38 |
| dlcompare.com | 24 |
| gamepressure.com | 22 |
| pokde.net | 14 |
| siliconera.com | 12 |
| pcgamer.com | 9 |
| steampageanalyzer.com | 5 |
| gamesradar.com | 4 |
| techspot.com | 3 |
| ginx.tv | 3 |
| partner.steamgames.com | 2 |
| mein-mmo.de | 2 |
| hp.com | 2 |
| tomshardware.com | 1 |
| neowin.net | 1 |
| gamespot.com | 1 |
| worthplaying.com | 1 |
| gamingbolt.com | 1 |
| cogconnected.com | 1 |
| pcgamesn.com | 1 |
| shacknews.com | 1 |

### 2.2 행사별 날짜와 출처 (할인 행사)

| 행사 | 유형 | 기간 | 1차 출처 | 2차 출처 | 신뢰도 |
|---|---|---|---|---|---|
| Steam Lunar New Year Sale 2019 | 계절 세일 | 2019-02-04 ~ 2019-02-11 | [pcgamer.com](https://www.pcgamer.com/the-steam-lunar-new-year-sale-2019-is-live-now) | [gamingbolt.com](https://gamingbolt.com/steam-lunar-new-year-sale-is-now-live-ends-february-11th) | high |
| Steam Summer Sale 2019 | 계절 세일 | 2019-06-25 ~ 2019-07-09 | [pcgamer.com](https://www.pcgamer.com/the-steam-summer-sale-2019-is-live/) |  | medium |
| Steam Halloween Sale 2019 | 테마 행사 | 2019-10-28 ~ 2019-11-01 | [techspot.com](https://www.techspot.com/news/82421-steam-halloween-autumn-winter-sales-dates-have-leaked.html) | [mein-mmo.de](https://mein-mmo.de/en/steam-leak-reveals-dates-for-halloween-autumn-and-winter-sales-2019,435231/) | medium |
| Steam Autumn Sale 2019 | 계절 세일 | 2019-11-26 ~ 2019-12-03 | [techspot.com](https://www.techspot.com/news/82421-steam-halloween-autumn-winter-sales-dates-have-leaked.html) | [mein-mmo.de](https://mein-mmo.de/en/steam-leak-reveals-dates-for-halloween-autumn-and-winter-sales-2019,435231/) | high |
| Steam Winter Sale 2019 | 계절 세일 | 2019-12-19 ~ 2020-01-02 | [techspot.com](https://www.techspot.com/news/82421-steam-halloween-autumn-winter-sales-dates-have-leaked.html) | [cogconnected.com](https://cogconnected.com/2019/10/steam-sale-dates-halloween-autumn-winter-leaked/) | high |
| Steam Lunar New Year Sale 2020 | 계절 세일 | 2020-01-23 ~ 2020-01-27 | [tomshardware.com](https://www.tomshardware.com/news/steam-sale-january-2020-cheap-pc-games) | [gamepressure.com](https://www.gamepressure.com/newsroom/launch-date-of-lunar-new-year-sale-2020-on-steam/z11628) | high |
| Steam Summer Sale 2020 | 계절 세일 | 2020-06-25 ~ 2020-07-09 | [neowin.net](https://www.neowin.net/news/steam-summer-sale-2020-will-begin-on-june-25-according-to-leak) | [pcgamesn.com](https://www.pcgamesn.com/steam-summer-sale-2020-dates-start-time) | high |
| Steam Digital Tabletop Fest 2020 | 테마 행사 | 2020-10-21 ~ 2020-10-26 | [gamingonlinux.com](https://www.gamingonlinux.com/2020/10/valve-have-released-the-steam-digital-tabletop-fest-schedule-sales-and-livestreams) | [shacknews.com](https://www.shacknews.com/article/120971/steam-digital-tabletop-fest-to-celebrate-the-digital-board-game-space-in-late-october) | high |
| Steam Halloween Sale 2020 | 테마 행사 | 2020-10-29 ~ 2020-11-02 | [gamepressure.com](https://www.gamepressure.com/newsroom/steam-sales-schedule-for-2020-leaked/z62578) | [hp.com](https://www.hp.com/us-en/shop/tech-takes/steam-sale-dates) | medium |
| Steam Autumn Sale 2020 | 계절 세일 | 2020-11-25 ~ 2020-12-01 | [pcgamer.com](https://www.pcgamer.com/steam-autumn-sale-2020) | [gamepressure.com](https://gamepressure.com/newsroom/steam-autumn-sale-2020-and-steam-awards-begin-tomorrow/z128e2) | high |
| Steam Winter Sale 2020 | 계절 세일 | 2020-12-22 ~ 2021-01-05 | [gamepressure.com](https://www.gamepressure.com/newsroom/steam-sales-schedule-for-2020-leaked/z62578) | [hp.com](https://www.hp.com/us-en/shop/tech-takes/steam-sale-dates) | medium |
| Steam Lunar New Year Sale 2021 | 계절 세일 | 2021-02-11 ~ 2021-02-15 | [gamespot.com](https://www.gamespot.com/articles/steam-lunar-new-year-sale-begins-soon-start-date-and-time-revealed/1100-6486327/) | [ginx.tv](https://www.ginx.tv/en/?p=32709) | high |
| Steam Summer Sale 2021 | 계절 세일 | 2021-06-24 ~ 2021-07-08 | [pcgamer.com](https://www.pcgamer.com/steam-summer-sale-2021) | [gamesradar.com](https://www.gamesradar.com/steam-sale-dates) | high |
| Steam Digital Tabletop Fest 2021 (RPG edition) | 테마 행사 | 2021-10-21 ~ 2021-10-25 | [gamepressure.com](https://www.gamepressure.com/newsroom/steam-halloween-sale-autumn-sale-and-winter-sale-2021-schedules/zf3ae6) | [pcgamer.com](https://pcgamer.com/steams-2021-digital-tabletop-fest-is-all-about-rpgs) | high |
| Steam Halloween Sale 2021 | 테마 행사 | 2021-10-28 ~ 2021-11-01 | [gamepressure.com](https://www.gamepressure.com/newsroom/steam-halloween-sale-autumn-sale-and-winter-sale-2021-schedules/zf3ae6) | [gamesradar.com](https://www.gamesradar.com/steam-sale-dates) | high |
| Steam Autumn Sale 2021 | 계절 세일 | 2021-11-24 ~ 2021-11-30 | [gamepressure.com](https://www.gamepressure.com/newsroom/steam-halloween-sale-autumn-sale-and-winter-sale-2021-schedules/zf3ae6) | [gamesradar.com](https://www.gamesradar.com/steam-sale-dates) | high |
| Steam Winter Sale 2021 | 계절 세일 | 2021-12-22 ~ 2022-01-05 | [gamepressure.com](https://www.gamepressure.com/newsroom/steam-halloween-sale-autumn-sale-and-winter-sale-2021-schedules/zf3ae6) | [pcgamer.com](https://www.pcgamer.com/steam-winter-sale-2021-live) | high |
| Steam Lunar New Year Sale 2022 | 계절 세일 | 2022-01-27 ~ 2022-02-03 | [gamesradar.com](https://www.gamesradar.com/uk/steam-lunar-new-year-sale-2022-when-it-ends-and-what-to-buy-first) | [pcgamer.com](https://www.pcgamer.com/steam-lunar-new-year-sale-2022) | high |
| Steam Remote Play Together Fest 2022 | 테마 행사 | 2022-02-28 ~ 2022-03-07 | [gamingonlinux.com](https://www.gamingonlinux.com/2022/02/steam-announces-changes-to-sales-for-devs-next-set-of-sale-dates-up) |  | medium |
| Steam JRPG Fest 2022 | 테마 행사 | 2022-03-14 ~ 2022-03-21 | [gamingonlinux.com](https://www.gamingonlinux.com/2022/02/steam-announces-changes-to-sales-for-devs-next-set-of-sale-dates-up) |  | high |
| Steam SimFest Hobby Edition 2022 | 테마 행사 | 2022-03-28 ~ 2022-04-04 | [gamingonlinux.com](https://www.gamingonlinux.com/2022/02/steam-announces-changes-to-sales-for-devs-next-set-of-sale-dates-up) |  | medium |
| Steam Die-a-lot (Roguelike) Fest 2022 | 테마 행사 | 2022-05-02 ~ 2022-05-09 | [gamingonlinux.com](https://www.gamingonlinux.com/2022/02/steam-announces-changes-to-sales-for-devs-next-set-of-sale-dates-up) |  | high |
| Steam Racing Fest 2022 | 테마 행사 | 2022-05-23 ~ 2022-05-30 | [worthplaying.com](https://worthplaying.com/article/2022/5/19/news/132042-steam-racing-fest-event-begins-next-week-filled-with-sales-demos-trivia-and-more) | [gamingonlinux.com](https://www.gamingonlinux.com/2022/02/steam-announces-changes-to-sales-for-devs-next-set-of-sale-dates-up) | high |
| Steam Summer Sale 2022 | 계절 세일 | 2022-06-23 ~ 2022-07-07 | [gamingonlinux.com](https://www.gamingonlinux.com/2022/02/steam-announces-changes-to-sales-for-devs-next-set-of-sale-dates-up) | [ginx.tv](https://www.ginx.tv/en/?p=32709) | high |
| Steam VR Fest 2022 | 테마 행사 | 2022-07-18 ~ 2022-07-25 | [ginx.tv](https://www.ginx.tv/en/?p=32709) |  | low |
| Steam Survival Fest 2022 | 테마 행사 | 2022-08-01 ~ 2022-08-08 | [gamingonlinux.com](https://www.gamingonlinux.com/2022/08/steam-survival-fest-is-live-now-until-august-8th) | [gamepressure.com](https://www.gamepressure.com/newsroom/steam-survival-fest-and-other-sales-scheduled/z647d7) | high |
| Steam Bash Bash 2022 | 테마 행사 | 2022-09-19 ~ 2022-09-26 | [gamingonlinux.com](https://www.gamingonlinux.com/2022/07/september-will-bring-the-melee-focused-steam-bash-bash-event) | [pcgamer.com](https://www.pcgamer.com/the-steam-bash-bash-is-a-violence-oriented-steam-sale-coming-in-september) | high |
| Steam Scream Fest 2022 | 테마 행사 | 2022-10-25 ~ 2022-11-01 | [gamingonlinux.com](https://www.gamingonlinux.com/2022/10/steam-scream-fest-2022-is-live-now-with-lots-of-discounts) | [pcgamer.com](https://www.pcgamer.com/steam-halloween-sale-2022) | high |
| Steam Autumn Sale 2022 | 계절 세일 | 2022-11-22 ~ 2022-11-29 | [gamingonlinux.com](https://www.gamingonlinux.com/2022/09/steam-drops-the-lunar-new-year-sale-were-getting-a-big-spring-sale-instead) | [pokde.net](https://pokde.net/gaming/pc-master-race/steam-sale-dates-2022) | high |
| Steam Winter Sale 2022 | 계절 세일 | 2022-12-22 ~ 2023-01-05 | [gamingonlinux.com](https://www.gamingonlinux.com/2022/09/steam-drops-the-lunar-new-year-sale-were-getting-a-big-spring-sale-instead) | [pokde.net](https://pokde.net/gaming/pc-master-race/steam-sale-dates-2022) | high |
| Steam Mystery Fest 2023 | 테마 행사 | 2023-02-20 ~ 2023-02-27 | [pokde.net](https://pokde.net/gaming/pc-master-race/steam-sale-dates-2023) | [siliconera.com](https://www.siliconera.com/valve-publishes-steam-sale-and-fest-schedule-for-2023/) | high |
| Steam Spring Sale 2023 | 계절 세일 | 2023-03-16 ~ 2023-03-23 | [pokde.net](https://pokde.net/gaming/pc-master-race/steam-sale-dates-2023) | [siliconera.com](https://www.siliconera.com/valve-publishes-steam-sale-and-fest-schedule-for-2023/) | high |
| Steam Puzzle Fest 2023 | 테마 행사 | 2023-04-24 ~ 2023-05-01 | [pokde.net](https://pokde.net/gaming/pc-master-race/steam-sale-dates-2023) | [siliconera.com](https://www.siliconera.com/valve-publishes-steam-sale-and-fest-schedule-for-2023/) | high |
| Steam Sports Fest 2023 | 테마 행사 | 2023-05-15 ~ 2023-05-22 | [pokde.net](https://pokde.net/gaming/pc-master-race/steam-sale-dates-2023) | [siliconera.com](https://www.siliconera.com/valve-publishes-steam-sale-and-fest-schedule-for-2023/) | high |
| Steam Summer Sale 2023 | 계절 세일 | 2023-06-29 ~ 2023-07-13 | [pokde.net](https://pokde.net/gaming/pc-master-race/steam-sale-dates-2023) | [siliconera.com](https://www.siliconera.com/valve-publishes-steam-sale-and-fest-schedule-for-2023/) | high |
| Steam Stealth Fest 2023 | 테마 행사 | 2023-07-24 ~ 2023-07-31 | [pokde.net](https://pokde.net/gaming/pc-master-race/steam-sale-dates-2023) | [siliconera.com](https://www.siliconera.com/valve-publishes-steam-sale-and-fest-schedule-for-2023/) | high |
| Steam Visual Novel Fest 2023 | 테마 행사 | 2023-08-07 ~ 2023-08-14 | [pokde.net](https://pokde.net/gaming/pc-master-race/steam-sale-dates-2023) | [siliconera.com](https://www.siliconera.com/valve-publishes-steam-sale-and-fest-schedule-for-2023/) | high |
| Steam Strategy Fest 2023 | 테마 행사 | 2023-08-28 ~ 2023-09-04 | [pokde.net](https://pokde.net/gaming/pc-master-race/steam-sale-dates-2023) | [siliconera.com](https://www.siliconera.com/valve-publishes-steam-sale-and-fest-schedule-for-2023/) | high |
| Steam SHMUP Fest 2023 | 테마 행사 | 2023-09-25 ~ 2023-10-02 | [pokde.net](https://pokde.net/gaming/pc-master-race/steam-sale-dates-2023) | [siliconera.com](https://www.siliconera.com/valve-publishes-steam-sale-and-fest-schedule-for-2023/) | high |
| Steam Scream Fest 2023 (Return of Steam Scream Fest) | 테마 행사 | 2023-10-26 ~ 2023-11-02 | [pokde.net](https://pokde.net/gaming/pc-master-race/steam-sale-dates-2023) | [siliconera.com](https://www.siliconera.com/valve-publishes-steam-sale-and-fest-schedule-for-2023/) | high |
| Steam Autumn Sale 2023 | 계절 세일 | 2023-11-21 ~ 2023-11-28 | [pokde.net](https://pokde.net/gaming/pc-master-race/steam-sale-dates-2023) | [siliconera.com](https://www.siliconera.com/valve-publishes-steam-sale-and-fest-schedule-for-2023/) | high |
| Steam Winter Sale 2023 | 계절 세일 | 2023-12-21 ~ 2024-01-04 | [pokde.net](https://pokde.net/gaming/pc-master-race/steam-sale-dates-2023) | [siliconera.com](https://www.siliconera.com/valve-publishes-steam-sale-and-fest-schedule-for-2023/) | high |
| Steam Capitalism and Economy Fest 2024 | 테마 행사 | 2024-01-08 ~ 2024-01-15 | [gamingonlinux.com](https://www.gamingonlinux.com/2024/03/valve-reveals-schedule-of-sales-events-for-the-rest-of-2024/) | [gamingonlinux.com](https://www.gamingonlinux.com/2023/09/valve-put-up-dates-for-2024-steam-sales-and-events) | high |
| Steam Pirates vs. Ninjas Fest 2024 | 테마 행사 | 2024-01-22 ~ 2024-01-29 | [gamingonlinux.com](https://www.gamingonlinux.com/2024/03/valve-reveals-schedule-of-sales-events-for-the-rest-of-2024/) | [gamingonlinux.com](https://www.gamingonlinux.com/2023/09/valve-put-up-dates-for-2024-steam-sales-and-events) | high |
| Steam Remote Play Together Fest 2024 | 테마 행사 | 2024-02-12 ~ 2024-02-19 | [gamingonlinux.com](https://www.gamingonlinux.com/2024/03/valve-reveals-schedule-of-sales-events-for-the-rest-of-2024/) | [gamingonlinux.com](https://www.gamingonlinux.com/2023/09/valve-put-up-dates-for-2024-steam-sales-and-events) | high |
| Steam Dinos vs. Robots Fest 2024 | 테마 행사 | 2024-02-26 ~ 2024-03-04 | [gamingonlinux.com](https://www.gamingonlinux.com/2024/03/valve-reveals-schedule-of-sales-events-for-the-rest-of-2024/) | [gamingonlinux.com](https://www.gamingonlinux.com/2023/09/valve-put-up-dates-for-2024-steam-sales-and-events) | high |
| Steam Spring Sale 2024 | 계절 세일 | 2024-03-14 ~ 2024-03-21 | [gamingonlinux.com](https://www.gamingonlinux.com/2024/03/valve-reveals-schedule-of-sales-events-for-the-rest-of-2024/) | [steampageanalyzer.com](https://www.steampageanalyzer.com/tools/steam-sale-calendar) | high |
| Steam Deckbuilders Fest 2024 | 테마 행사 | 2024-03-25 ~ 2024-04-01 | [gamingonlinux.com](https://www.gamingonlinux.com/2024/03/valve-reveals-schedule-of-sales-events-for-the-rest-of-2024/) | [gamingonlinux.com](https://www.gamingonlinux.com/2023/09/valve-put-up-dates-for-2024-steam-sales-and-events) | high |
| Steam FPS Fest 2024 | 테마 행사 | 2024-04-15 ~ 2024-04-22 | [gamingonlinux.com](https://www.gamingonlinux.com/2024/03/valve-reveals-schedule-of-sales-events-for-the-rest-of-2024/) |  | medium |
| Steam Farming Fest 2024 | 테마 행사 | 2024-04-29 ~ 2024-05-06 | [gamingonlinux.com](https://www.gamingonlinux.com/2024/03/valve-reveals-schedule-of-sales-events-for-the-rest-of-2024/) |  | medium |
| Steam Endless Replayability Fest 2024 | 테마 행사 | 2024-05-13 ~ 2024-05-20 | [gamingonlinux.com](https://www.gamingonlinux.com/2024/03/valve-reveals-schedule-of-sales-events-for-the-rest-of-2024/) |  | medium |
| Steam Open World Survival Crafting Fest 2024 | 테마 행사 | 2024-05-27 ~ 2024-06-03 | [gamingonlinux.com](https://www.gamingonlinux.com/2024/03/valve-reveals-schedule-of-sales-events-for-the-rest-of-2024/) |  | medium |
| Steam Summer Sale 2024 | 계절 세일 | 2024-06-27 ~ 2024-07-11 | [gamingonlinux.com](https://www.gamingonlinux.com/2024/03/valve-reveals-schedule-of-sales-events-for-the-rest-of-2024/) | [steampageanalyzer.com](https://www.steampageanalyzer.com/tools/steam-sale-calendar) | high |
| Steam Tower Defense Fest 2024 | 테마 행사 | 2024-07-29 ~ 2024-08-05 | [gamingonlinux.com](https://www.gamingonlinux.com/2024/03/valve-reveals-schedule-of-sales-events-for-the-rest-of-2024/) |  | medium |
| Steam Fighting Games Fest 2024 | 테마 행사 | 2024-08-05 ~ 2024-08-12 | [gamingonlinux.com](https://www.gamingonlinux.com/2024/03/valve-reveals-schedule-of-sales-events-for-the-rest-of-2024/) |  | medium |
| Steam Rhythm Fest 2024 | 테마 행사 | 2024-08-19 ~ 2024-08-26 | [gamingonlinux.com](https://www.gamingonlinux.com/2024/03/valve-reveals-schedule-of-sales-events-for-the-rest-of-2024/) |  | medium |
| Steam Space Exploration Fest 2024 | 테마 행사 | 2024-09-02 ~ 2024-09-09 | [gamingonlinux.com](https://www.gamingonlinux.com/2024/03/valve-reveals-schedule-of-sales-events-for-the-rest-of-2024/) |  | medium |
| Steam Planes, Trains, and Automobiles Fest 2024 | 테마 행사 | 2024-09-16 ~ 2024-09-23 | [gamingonlinux.com](https://www.gamingonlinux.com/2024/03/valve-reveals-schedule-of-sales-events-for-the-rest-of-2024/) |  | medium |
| Steam Turn-based RPG Fest 2024 | 테마 행사 | 2024-09-30 ~ 2024-10-07 | [gamingonlinux.com](https://www.gamingonlinux.com/2024/03/valve-reveals-schedule-of-sales-events-for-the-rest-of-2024/) |  | medium |
| Steam Scream Fest 3 (2024) | 테마 행사 | 2024-10-28 ~ 2024-11-04 | [gamingonlinux.com](https://www.gamingonlinux.com/2024/03/valve-reveals-schedule-of-sales-events-for-the-rest-of-2024/) |  | medium |
| Steam Cooking Fest 2024 | 테마 행사 | 2024-11-11 ~ 2024-11-18 | [gamingonlinux.com](https://www.gamingonlinux.com/2024/03/valve-reveals-schedule-of-sales-events-for-the-rest-of-2024/) |  | medium |
| Steam Autumn Sale 2024 | 계절 세일 | 2024-11-27 ~ 2024-12-04 | [gamingonlinux.com](https://www.gamingonlinux.com/2024/03/valve-reveals-schedule-of-sales-events-for-the-rest-of-2024/) | [steampageanalyzer.com](https://www.steampageanalyzer.com/tools/steam-sale-calendar) | high |
| Steam Winter Sale 2024 | 계절 세일 | 2024-12-19 ~ 2025-01-02 | [gamingonlinux.com](https://www.gamingonlinux.com/2024/03/valve-reveals-schedule-of-sales-events-for-the-rest-of-2024/) | [steampageanalyzer.com](https://www.steampageanalyzer.com/tools/steam-sale-calendar) | high |
| Steam Real-Time Strategy Fest 2025 | 테마 행사 | 2025-01-20 ~ 2025-01-27 | [fullcleared.com](https://fullcleared.com/news/steam-shares-dates-for-themed-sale-events-for-rest-of-2025/) |  | medium |
| Steam Idler Fest 2025 | 테마 행사 | 2025-02-03 ~ 2025-02-10 | [fullcleared.com](https://fullcleared.com/news/steam-shares-dates-for-themed-sale-events-for-rest-of-2025/) |  | medium |
| Steam Couch Co-Op Fest 2025 | 테마 행사 | 2025-02-10 ~ 2025-02-17 | [fullcleared.com](https://fullcleared.com/news/steam-shares-dates-for-themed-sale-events-for-rest-of-2025/) | [gamepressure.com](https://www.gamepressure.com/newsroom/steam-sale-dates-for-2025-have-been-revealed-steam-autumn-sale-ge/zb7974) | high |
| Steam Visual Novel Fest 2025 | 테마 행사 | 2025-03-03 ~ 2025-03-10 | [fullcleared.com](https://fullcleared.com/news/steam-shares-dates-for-themed-sale-events-for-rest-of-2025/) | [gamepressure.com](https://www.gamepressure.com/newsroom/steam-sale-dates-for-2025-have-been-revealed-steam-autumn-sale-ge/zb7974) | high |
| Steam Spring Sale 2025 | 계절 세일 | 2025-03-13 ~ 2025-03-20 | [fullcleared.com](https://fullcleared.com/news/steam-shares-dates-for-themed-sale-events-for-rest-of-2025/) | [gamepressure.com](https://www.gamepressure.com/newsroom/steam-sale-dates-for-2025-have-been-revealed-steam-autumn-sale-ge/zb7974) | high |
| Steam City Builder & Colony Sim Fest 2025 | 테마 행사 | 2025-03-24 ~ 2025-03-31 | [fullcleared.com](https://fullcleared.com/news/steam-shares-dates-for-themed-sale-events-for-rest-of-2025/) |  | medium |
| Steam Sokoban Fest 2025 | 테마 행사 | 2025-04-21 ~ 2025-04-28 | [fullcleared.com](https://fullcleared.com/news/steam-shares-dates-for-themed-sale-events-for-rest-of-2025/) |  | medium |
| Steam Wargames Fest 2025 | 테마 행사 | 2025-04-28 ~ 2025-05-05 | [fullcleared.com](https://fullcleared.com/news/steam-shares-dates-for-themed-sale-events-for-rest-of-2025/) |  | medium |
| Steam Creature Collector Fest 2025 | 테마 행사 | 2025-05-12 ~ 2025-05-19 | [fullcleared.com](https://fullcleared.com/news/steam-shares-dates-for-themed-sale-events-for-rest-of-2025/) |  | medium |
| Steam Zombies vs. Vampires Fest 2025 | 테마 행사 | 2025-05-26 ~ 2025-06-02 | [fullcleared.com](https://fullcleared.com/news/steam-shares-dates-for-themed-sale-events-for-rest-of-2025/) |  | medium |
| Steam Fishing Fest 2025 | 테마 행사 | 2025-06-16 ~ 2025-06-23 | [fullcleared.com](https://fullcleared.com/news/steam-shares-dates-for-themed-sale-events-for-rest-of-2025/) |  | medium |
| Steam Summer Sale 2025 | 계절 세일 | 2025-06-26 ~ 2025-07-10 | [fullcleared.com](https://fullcleared.com/news/steam-shares-dates-for-themed-sale-events-for-rest-of-2025/) | [steampageanalyzer.com](https://www.steampageanalyzer.com/tools/steam-sale-calendar) | high |
| Steam Automation Fest 2025 | 테마 행사 | 2025-07-14 ~ 2025-07-21 | [fullcleared.com](https://fullcleared.com/news/steam-shares-dates-for-themed-sale-events-for-rest-of-2025/) | [gamepressure.com](https://www.gamepressure.com/newsroom/steam-sale-dates-for-2025-have-been-revealed-steam-autumn-sale-ge/zb7974) | high |
| Steam Racing Fest 2025 | 테마 행사 | 2025-07-28 ~ 2025-08-04 | [fullcleared.com](https://fullcleared.com/news/steam-shares-dates-for-themed-sale-events-for-rest-of-2025/) | [gamepressure.com](https://www.gamepressure.com/newsroom/steam-sale-dates-for-2025-have-been-revealed-steam-autumn-sale-ge/zb7974) | high |
| Steam 4X Fest 2025 | 테마 행사 | 2025-08-11 ~ 2025-08-18 | [fullcleared.com](https://fullcleared.com/news/steam-shares-dates-for-themed-sale-events-for-rest-of-2025/) | [gamepressure.com](https://www.gamepressure.com/newsroom/steam-sale-dates-for-2025-have-been-revealed-steam-autumn-sale-ge/zb7974) | high |
| Steam Third Person Shooter Fest 2025 | 테마 행사 | 2025-08-25 ~ 2025-09-01 | [fullcleared.com](https://fullcleared.com/news/steam-shares-dates-for-themed-sale-events-for-rest-of-2025/) | [gamepressure.com](https://www.gamepressure.com/newsroom/steam-sale-dates-for-2025-have-been-revealed-steam-autumn-sale-ge/zb7974) | high |
| Steam Political Sim Fest 2025 | 테마 행사 | 2025-09-08 ~ 2025-09-15 | [fullcleared.com](https://fullcleared.com/news/steam-shares-dates-for-themed-sale-events-for-rest-of-2025/) | [gamepressure.com](https://www.gamepressure.com/newsroom/steam-sale-dates-for-2025-have-been-revealed-steam-autumn-sale-ge/zb7974) | high |
| Steam Autumn Sale 2025 | 계절 세일 | 2025-09-29 ~ 2025-10-06 | [fullcleared.com](https://fullcleared.com/news/steam-shares-dates-for-themed-sale-events-for-rest-of-2025/) | [gamepressure.com](https://www.gamepressure.com/newsroom/steam-sale-dates-for-2025-have-been-revealed-steam-autumn-sale-ge/zb7974) | high |
| Steam Scream 4 (2025) | 테마 행사 | 2025-10-27 ~ 2025-11-03 | [fullcleared.com](https://fullcleared.com/news/steam-shares-dates-for-themed-sale-events-for-rest-of-2025/) | [gamepressure.com](https://www.gamepressure.com/newsroom/steam-sale-dates-for-2025-have-been-revealed-steam-autumn-sale-ge/zb7974) | high |
| Steam Animal Fest 2025 | 테마 행사 | 2025-11-10 ~ 2025-11-17 | [fullcleared.com](https://fullcleared.com/news/steam-shares-dates-for-themed-sale-events-for-rest-of-2025/) | [gamepressure.com](https://www.gamepressure.com/newsroom/steam-sale-dates-for-2025-have-been-revealed-steam-autumn-sale-ge/zb7974) | high |
| Steam Sports Fest 2025 | 테마 행사 | 2025-12-08 ~ 2025-12-15 | [fullcleared.com](https://fullcleared.com/news/steam-shares-dates-for-themed-sale-events-for-rest-of-2025/) | [gamepressure.com](https://www.gamepressure.com/newsroom/steam-sale-dates-for-2025-have-been-revealed-steam-autumn-sale-ge/zb7974) | high |
| Steam Winter Sale 2025 | 계절 세일 | 2025-12-18 ~ 2026-01-05 | [fullcleared.com](https://fullcleared.com/news/steam-shares-dates-for-themed-sale-events-for-rest-of-2025/) | [gamepressure.com](https://www.gamepressure.com/newsroom/steam-sale-dates-for-2025-have-been-revealed-steam-autumn-sale-ge/zb7974) | high |
| Steam Detective Fest 2026 | 테마 행사 | 2026-01-12 ~ 2026-01-19 | [fullcleared.com](https://fullcleared.com/news/steam-shares-full-events-schedule-for-2026/) | [dlcompare.com](https://www.dlcompare.com/gaming-news/valve-reveals-the-full-lineup-of-steam-events-scheduled-throughout-2026-70170) | high |
| Steam Board Game Fest 2026 | 테마 행사 | 2026-01-26 ~ 2026-02-02 | [fullcleared.com](https://fullcleared.com/news/steam-shares-full-events-schedule-for-2026/) | [dlcompare.com](https://www.dlcompare.com/gaming-news/valve-reveals-the-full-lineup-of-steam-events-scheduled-throughout-2026-70170) | high |
| Steam Typing Fest 2026 | 테마 행사 | 2026-02-05 ~ 2026-02-09 | [fullcleared.com](https://fullcleared.com/news/steam-shares-full-events-schedule-for-2026/) | [dlcompare.com](https://www.dlcompare.com/gaming-news/valve-reveals-the-full-lineup-of-steam-events-scheduled-throughout-2026-70170) | high |
| Steam PvP Fest 2026 | 테마 행사 | 2026-02-09 ~ 2026-02-16 | [fullcleared.com](https://fullcleared.com/news/steam-shares-full-events-schedule-for-2026/) | [dlcompare.com](https://www.dlcompare.com/gaming-news/valve-reveals-the-full-lineup-of-steam-events-scheduled-throughout-2026-70170) | high |
| Steam Horse Fest 2026 | 테마 행사 | 2026-02-19 ~ 2026-02-23 | [fullcleared.com](https://fullcleared.com/news/steam-shares-full-events-schedule-for-2026/) | [dlcompare.com](https://www.dlcompare.com/gaming-news/valve-reveals-the-full-lineup-of-steam-events-scheduled-throughout-2026-70170) | high |
| Steam Tower Defense Fest 2026 | 테마 행사 | 2026-03-09 ~ 2026-03-16 | [fullcleared.com](https://fullcleared.com/news/steam-shares-full-events-schedule-for-2026/) | [dlcompare.com](https://www.dlcompare.com/gaming-news/valve-reveals-the-full-lineup-of-steam-events-scheduled-throughout-2026-70170) | high |
| Steam Spring Sale 2026 | 계절 세일 | 2026-03-19 ~ 2026-03-26 | [fullcleared.com](https://fullcleared.com/news/steam-shares-full-events-schedule-for-2026/) | [dlcompare.com](https://www.dlcompare.com/gaming-news/valve-reveals-the-full-lineup-of-steam-events-scheduled-throughout-2026-70170) | high |
| Steam House & Home Fest 2026 | 테마 행사 | 2026-03-30 ~ 2026-04-06 | [fullcleared.com](https://fullcleared.com/news/steam-shares-full-events-schedule-for-2026/) | [dlcompare.com](https://www.dlcompare.com/gaming-news/valve-reveals-the-full-lineup-of-steam-events-scheduled-throughout-2026-70170) | high |
| Steam Hidden Object Fest 2026 | 테마 행사 | 2026-04-09 ~ 2026-04-13 | [fullcleared.com](https://fullcleared.com/news/steam-shares-full-events-schedule-for-2026/) | [dlcompare.com](https://www.dlcompare.com/gaming-news/valve-reveals-the-full-lineup-of-steam-events-scheduled-throughout-2026-70170) | high |
| Steam Medieval Fest 2026 | 테마 행사 | 2026-04-20 ~ 2026-04-27 | [fullcleared.com](https://fullcleared.com/news/steam-shares-full-events-schedule-for-2026/) | [dlcompare.com](https://www.dlcompare.com/gaming-news/valve-reveals-the-full-lineup-of-steam-events-scheduled-throughout-2026-70170) | high |
| Steam Deckbuilders Fest 2026 | 테마 행사 | 2026-05-04 ~ 2026-05-11 | [fullcleared.com](https://fullcleared.com/news/steam-shares-full-events-schedule-for-2026/) | [dlcompare.com](https://www.dlcompare.com/gaming-news/valve-reveals-the-full-lineup-of-steam-events-scheduled-throughout-2026-70170) | high |
| Steam Ocean Fest 2026 | 테마 행사 | 2026-05-18 ~ 2026-05-25 | [fullcleared.com](https://fullcleared.com/news/steam-shares-full-events-schedule-for-2026/) | [dlcompare.com](https://www.dlcompare.com/gaming-news/valve-reveals-the-full-lineup-of-steam-events-scheduled-throughout-2026-70170) | high |
| Steam Bullet Fest 2026 | 테마 행사 | 2026-06-08 ~ 2026-06-15 | [fullcleared.com](https://fullcleared.com/news/steam-shares-full-events-schedule-for-2026/) | [dlcompare.com](https://www.dlcompare.com/gaming-news/valve-reveals-the-full-lineup-of-steam-events-scheduled-throughout-2026-70170) | high |
| Steam Summer Sale 2026 | 계절 세일 | 2026-06-25 ~ 2026-07-09 | [fullcleared.com](https://fullcleared.com/news/steam-shares-full-events-schedule-for-2026/) | [dlcompare.com](https://www.dlcompare.com/gaming-news/valve-reveals-the-full-lineup-of-steam-events-scheduled-throughout-2026-70170) | high |
| Steam Social Deduction Fest 2026 | 테마 행사 | 2026-07-13 ~ 2026-07-16 | [fullcleared.com](https://fullcleared.com/news/steam-shares-full-events-schedule-for-2026/) | [dlcompare.com](https://www.dlcompare.com/gaming-news/valve-reveals-the-full-lineup-of-steam-events-scheduled-throughout-2026-70170) | high |
| Steam Train Fest 2026 | 테마 행사 | 2026-07-20 ~ 2026-07-27 | [fullcleared.com](https://fullcleared.com/news/steam-shares-full-events-schedule-for-2026/) | [dlcompare.com](https://www.dlcompare.com/gaming-news/valve-reveals-the-full-lineup-of-steam-events-scheduled-throughout-2026-70170) | high |
| Steam Cyberpunk Fest 2026 | 테마 행사 | 2026-08-03 ~ 2026-08-10 | [fullcleared.com](https://fullcleared.com/news/steam-shares-full-events-schedule-for-2026/) | [dlcompare.com](https://www.dlcompare.com/gaming-news/valve-reveals-the-full-lineup-of-steam-events-scheduled-throughout-2026-70170) | high |
| Steam Pins & Pegs Fest 2026 | 테마 행사 | 2026-08-17 ~ 2026-08-20 | [fullcleared.com](https://fullcleared.com/news/steam-shares-full-events-schedule-for-2026/) | [dlcompare.com](https://www.dlcompare.com/gaming-news/valve-reveals-the-full-lineup-of-steam-events-scheduled-throughout-2026-70170) | high |
| Steam PvE Survival Crafting Fest 2026 | 테마 행사 | 2026-08-31 ~ 2026-09-07 | [fullcleared.com](https://fullcleared.com/news/steam-shares-full-events-schedule-for-2026/) | [dlcompare.com](https://www.dlcompare.com/gaming-news/valve-reveals-the-full-lineup-of-steam-events-scheduled-throughout-2026-70170) | high |
| Steam Programming Fest 2026 | 테마 행사 | 2026-09-10 ~ 2026-09-14 | [fullcleared.com](https://fullcleared.com/news/steam-shares-full-events-schedule-for-2026/) | [dlcompare.com](https://www.dlcompare.com/gaming-news/valve-reveals-the-full-lineup-of-steam-events-scheduled-throughout-2026-70170) | high |
| Steam Party-Based RPG Fest 2026 | 테마 행사 | 2026-09-14 ~ 2026-09-21 | [fullcleared.com](https://fullcleared.com/news/steam-shares-full-events-schedule-for-2026/) | [dlcompare.com](https://www.dlcompare.com/gaming-news/valve-reveals-the-full-lineup-of-steam-events-scheduled-throughout-2026-70170) | high |
| Steam Autumn Sale 2026 | 계절 세일 | 2026-10-01 ~ 2026-10-08 | [fullcleared.com](https://fullcleared.com/news/steam-shares-full-events-schedule-for-2026/) | [dlcompare.com](https://www.dlcompare.com/gaming-news/valve-reveals-the-full-lineup-of-steam-events-scheduled-throughout-2026-70170) | high |
| Steam Cooking Fest 2026 | 테마 행사 | 2026-10-12 ~ 2026-10-19 | [fullcleared.com](https://fullcleared.com/news/steam-shares-full-events-schedule-for-2026/) | [dlcompare.com](https://www.dlcompare.com/gaming-news/valve-reveals-the-full-lineup-of-steam-events-scheduled-throughout-2026-70170) | high |
| Steam Scream V Fest 2026 | 테마 행사 | 2026-10-26 ~ 2026-11-02 | [fullcleared.com](https://fullcleared.com/news/steam-shares-full-events-schedule-for-2026/) | [dlcompare.com](https://www.dlcompare.com/gaming-news/valve-reveals-the-full-lineup-of-steam-events-scheduled-throughout-2026-70170) | high |
| Steam Auto-Battler RPG Fest 2026 | 테마 행사 | 2026-11-16 ~ 2026-11-23 | [partner.steamgames.com](https://partner.steamgames.com/doc/marketing/upcoming_events) | [fullcleared.com](https://fullcleared.com/news/steam-shares-full-events-schedule-for-2026/) | high |
| Steam Winter Sale 2026 | 계절 세일 | 2026-12-17 ~ 2027-01-04 | [partner.steamgames.com](https://partner.steamgames.com/doc/marketing/upcoming_events) | [fullcleared.com](https://fullcleared.com/news/steam-shares-full-events-schedule-for-2026/) | high |

### 2.3 비할인 행사 (통제 변수용)

| 행사 | 기간 | 1차 출처 | 2차 출처 |
|---|---|---|---|
| Steam Next Fest February 2022 | 2022-02-21 ~ 2022-02-28 | [gamingonlinux.com](https://www.gamingonlinux.com/2022/02/steam-announces-changes-to-sales-for-devs-next-set-of-sale-dates-up) |  |
| Steam Next Fest October 2022 | 2022-10-03 ~ 2022-10-10 | [gamepressure.com](https://www.gamepressure.com/newsroom/steam-survival-fest-and-other-sales-scheduled/z647d7) |  |
| Steam Next Fest June 2023 | 2023-06-19 ~ 2023-06-26 | [pokde.net](https://pokde.net/gaming/pc-master-race/steam-sale-dates-2023) | [siliconera.com](https://www.siliconera.com/valve-publishes-steam-sale-and-fest-schedule-for-2023/) |
| Steam Next Fest October 2023 | 2023-10-09 ~ 2023-10-16 | [pokde.net](https://pokde.net/gaming/pc-master-race/steam-sale-dates-2023) | [siliconera.com](https://www.siliconera.com/valve-publishes-steam-sale-and-fest-schedule-for-2023/) |
| Steam Next Fest February 2024 | 2024-02-05 ~ 2024-02-12 | [gamingonlinux.com](https://www.gamingonlinux.com/2023/09/valve-put-up-dates-for-2024-steam-sales-and-events) |  |
| Steam Next Fest June 2024 | 2024-06-10 ~ 2024-06-17 | [gamingonlinux.com](https://www.gamingonlinux.com/2024/03/valve-reveals-schedule-of-sales-events-for-the-rest-of-2024/) |  |
| Steam Next Fest October 2024 | 2024-10-14 ~ 2024-10-21 | [gamingonlinux.com](https://www.gamingonlinux.com/2024/03/valve-reveals-schedule-of-sales-events-for-the-rest-of-2024/) |  |
| Steam Next Fest February 2025 | 2025-02-24 ~ 2025-03-03 | [fullcleared.com](https://fullcleared.com/news/steam-shares-dates-for-themed-sale-events-for-rest-of-2025/) | [gamepressure.com](https://www.gamepressure.com/newsroom/steam-sale-dates-for-2025-have-been-revealed-steam-autumn-sale-ge/zb7974) |
| Steam Next Fest June 2025 | 2025-06-09 ~ 2025-06-16 | [fullcleared.com](https://fullcleared.com/news/steam-shares-dates-for-themed-sale-events-for-rest-of-2025/) |  |
| Steam Next Fest October 2025 | 2025-10-13 ~ 2025-10-20 | [fullcleared.com](https://fullcleared.com/news/steam-shares-dates-for-themed-sale-events-for-rest-of-2025/) | [gamepressure.com](https://www.gamepressure.com/newsroom/steam-sale-dates-for-2025-have-been-revealed-steam-autumn-sale-ge/zb7974) |
| Steam Next Fest February 2026 | 2026-02-23 ~ 2026-03-02 | [fullcleared.com](https://fullcleared.com/news/steam-shares-full-events-schedule-for-2026/) | [dlcompare.com](https://www.dlcompare.com/gaming-news/valve-reveals-the-full-lineup-of-steam-events-scheduled-throughout-2026-70170) |
| Steam Next Fest June 2026 | 2026-06-15 ~ 2026-06-22 | [fullcleared.com](https://fullcleared.com/news/steam-shares-full-events-schedule-for-2026/) | [dlcompare.com](https://www.dlcompare.com/gaming-news/valve-reveals-the-full-lineup-of-steam-events-scheduled-throughout-2026-70170) |
| Steam Next Fest October 2026 | 2026-10-19 ~ 2026-10-26 | [fullcleared.com](https://fullcleared.com/news/steam-shares-full-events-schedule-for-2026/) | [dlcompare.com](https://www.dlcompare.com/gaming-news/valve-reveals-the-full-lineup-of-steam-events-scheduled-throughout-2026-70170) |
| Immersive Storylines Game Festival 2026 | 2026-11-03 ~ 2026-11-11 | [gamewatcher.com](https://www.gamewatcher.com/steam-sale-list-2026) |  |
