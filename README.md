# Find Game Codes — Public Feeds & Verification Standard

Documentation for the public feeds, verification model, and bilingual directory structure of **[Find Game Codes](https://findgamecodes.com/)**.

## Public Endpoints & Feeds

| Resource | URL | Description |
| :--- | :--- | :--- |
| **Root Gateway (EN / KO)** | `https://findgamecodes.com/` | Featured active-code games and direct bilingual entry points. |
| **English Codes Hub** | `https://findgamecodes.com/en/games` | Searchable index of 630+ active mobile & PC games with verified redeem codes. |
| **Korean Codes Hub** | `https://findgamecodes.com/ko/games` | 한국어 모바일·PC 게임 공식 쿠폰·리딤 코드 목록. |
| **A–Z Directories** | `https://findgamecodes.com/en/games/directory` · `https://findgamecodes.com/ko/games/directory` | Complete alphabetical directories of games with verified active codes. |
| **RSS Feeds (WebSub enabled)** | `https://findgamecodes.com/en/feed.xml` · `https://findgamecodes.com/ko/feed.xml` | Real-time feed of recently updated game code pages. |
| **LLM & Crawler Index** | `https://findgamecodes.com/llms.txt` · `https://findgamecodes.com/sitemap.xml` | Structured site summary and bilingual XML sitemaps. |

## Verification & Anti-Slop Rules

Every published coupon code on [Find Game Codes](https://findgamecodes.com/) passes automated evidence checks:

1. **Concrete Source Evidence**: Requires a verifiable source URL (official site, publisher forum, official social channel, or verified late-2026 tracker) and explicit code-label context — bare homepage URLs and speculative codes are rejected.
2. **Evidence Date vs. Check Date**: Separates the original observed publication/evidence date from subsequent automated refresh checks.
3. **Automatic Expiry Pruning**: Codes with documented past expiry dates are moved to the expired archive rather than shown as active.
4. **Honest Status Labeling**: Redemption still depends on server region, account level, and time windows; official redemption links are shown whenever verified.

## Example Game Code Pages

- [Solo Leveling: ARISE Codes (EN)](https://findgamecodes.com/en/games/solo-leveling-arise/codes) · [나 혼자만 레벨업:어라이즈 쿠폰 (KO)](https://findgamecodes.com/ko/games/solo-leveling-arise/codes)
- [Genshin Impact Codes (EN)](https://findgamecodes.com/en/games/genshin-impact-com-mihoyo-genshinimpact/codes) · [원신 쿠폰 코드 (KO)](https://findgamecodes.com/ko/games/genshin-impact-com-mihoyo-genshinimpact/codes)
- [AFK Journey Codes (EN)](https://findgamecodes.com/en/games/afk-journey-com-farlightgames-igame-gp/codes) · [AFK: 새로운 여정 쿠폰 (KO)](https://findgamecodes.com/ko/games/afk-journey-com-farlightgames-igame-gp/codes)
