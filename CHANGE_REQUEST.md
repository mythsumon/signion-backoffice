# SIGNION Backoffice — Change Request (CR-2026-12)

- **Prototype:** `prototype/index.html` (commit `b67077c`, repo `mythsumon/signion-backoffice`)
- **Scope:** 6 changes (CR-05 removed). Screen names stay in Korean so they match the prototype.
- **Language:** English + မြန်မာ
- **Note:** The prototype data is sample data. Legal text (약관) needs a legal review.

| # | Change | Screen / route | Difficulty | Phase |
|---|---|---|---|---|
| CR-01 | Abusing 유형별 현황 card | Abusing Monitor 1차 › 대시보드 | 🟡 Medium | 1 |
| CR-02 | OCR 판독값 + 여권 얼굴 ↔ 셀카 | Abusing Monitor 1차 › session detail › 「여권 · 얼굴」 | 🟡 Medium | 1 |
| CR-03 | IP · 위치 tab | Abusing Monitor 1차 › session detail › 「IP · 위치」 | 🟡 tables / 🔴 map | tables 1, map 2 |
| CR-04 | 사용서비스 module tree + 7 성인 인증 설정 | 인증거래처관리 › 거래정보 | 🟢 Easy | 1 |
| ~~CR-05~~ | ~~성인인증관리~~ — removed from scope | — | — | — |
| CR-06 | 약관관리 (new menu) | `#/terms` | 🟡 Medium | 1 |
| CR-07 | Action buttons in the panel header | All split list/detail screens | 🟢 Easy (UI only) | 1 |

**Recommended order:** CR-07 → CR-04 → CR-06 → CR-01 → CR-02 → CR-03 (tables) → CR-03 (map, phase 2).

> **မြန်မာ:** ပြောင်းလဲမှု ၆ ခု ရှိပါတယ် (CR-05 ဖယ်ပြီး)။ လွယ်တာ (🟢) တွေကို အရင်လုပ်ပြီး CR-03 ထဲက မြေပုံကို 2차 (phase 2) မှာ လုပ်ဖို့ အကြံပြုပါတယ်။ Screen နာမည်တွေကို prototype နဲ့ ကိုက်အောင် ကိုရီးယားလို ထားပါတယ်။

---

## CR-01 · Abusing 유형별 현황 card

**Where:** Abusing Monitor 1차 › 대시보드. The card sits next to 「많이 걸린 룰」. 「최근 차단」 moves to full width below it.

**Requirement**
- Count the detected sessions per abuse type for the selected period. Show the count and a bar for each type.
- Clicking a type opens 탐지 내역 filtered by that type, and adds a 유형 filter chip.
- Type ↔ rule mapping (keep it in config or code so it can change):

| Type | Rules |
|---|---|
| IP | B03, B06 |
| OCR | A04, A05, A07, C03, C05 |
| FACE | A01, A02, A03, A06, C01, C04 |
| API | B02, B05 |
| Device | B01, B04, C02 |

- One session can hit rules of several types. It is then counted once in each of those types.

**Data / API**
- `GET /abuse/stats/types?from&to` → `[{type, count}]`
- 탐지 내역 list takes a new filter param: `type`

**Acceptance**
- Each count equals the number of sessions in the period with at least one rule of that type.
- Clicking a type shows only those sessions, and the chip can be removed.

> **မြန်မာ:** Abuse type ၅ မျိုး (IP, OCR, FACE, API, Device) အလိုက် session အရေအတွက်ကို ပြတဲ့ card ပါ။ Rule code တွေကို type နဲ့ mapping လုပ်ပြီး `GROUP BY` နဲ့ count ယူရုံပါ။ Session တစ်ခုက type အများကြီးမှာ ပါနိုင်ပါတယ်။ Type ကို click နှိပ်ရင် 탐지 내역 ကို အဲ့ type နဲ့ filter လုပ်ပြရပါမယ်။

---

## CR-02 · OCR 판독값 + 여권 얼굴 ↔ 셀카

**Where:** Session detail › 「여권 · 얼굴」 tab

**Requirement**
- **OCR 판독값:** a table next to the passport image with field, value read and confidence. Fields: 성명, 여권번호, 국적, 생년월일, 성별, 만료일, MRZ check. Highlight fields with low confidence.
- **Face comparison:** show the passport face (cropped) and the selfie side by side, with the face match score.
- Images are **blurred by default**. Only roles with permission can unblur them, and every unblur is written to the audit log.

**Data / API**
- `GET /abuse/sessions/{id}/ocr` → `[{field, value, confidence}]`
- `GET /abuse/sessions/{id}/faces` → `{passportFaceUrl, selfieUrl, score}` (signed URL, short expiry)

**⚠️ Check before you build:** confirm how long the passport and selfie images are kept. If the current policy deletes the images right after verification, this screen can't show them. In that case, show only the score and the OCR values.

**Acceptance**
- The OCR values match the stored result for the session.
- Users without permission see only blurred images, and unblurring is logged.

> **မြန်မာ:** Passport ပုံဘေးမှာ OCR က ဖတ်ထားတဲ့ data (တန်ဖိုး + confidence) ကို table နဲ့ ပြပါမယ်။ Passport မျက်နှာနဲ့ selfie ကို ဘေးချင်းယှဉ်ပြပါမယ်။ ⚠️ ပုံတွေကို ဘယ်လောက်ကြာ သိမ်းထားသလဲ အရင်စစ်ပါ။ ချက်ချင်းဖျက်တဲ့ policy ဆိုရင် ပုံမပြဘဲ score နဲ့ OCR data ပဲ ပြပါ။ ပုံကို default မှာ blur လုပ်ထားပြီး blur ဖွင့်တိုင်း audit log ရေးရပါမယ်။

---

## CR-03 · IP · 위치 tab

**Where:** Session detail › new tab 「IP · 위치 N」. N is the number of times the same passport was used.

**Requirement, phase 1 (tables)**
- **Summary:** total uses, number of 거래처 (tenants), places, IPs and devices, and long-distance jumps.
- **사용 내역:** every verification done with the same passport (matched by passport-number hash). Columns: date/time, 거래처, IP, location, device, result.
- **같은 IP의 다른 여권:** other passports verified from the same IP(s).

**Requirement, phase 2 (map)**
- Plot the places on a map with numbered markers and auto-fit zoom. Clicking a row highlights its marker.
- This needs a GeoIP DB (for example MaxMind GeoLite2) and a map library (for example Leaflet).
- VPN and proxy IPs can return the wrong location. Mark them as "추정".

**Data / API**
- `GET /abuse/passports/{hash}/uses` → `[{dt, tenant, ip, geo?, device, result}]`
- `GET /abuse/ips/{ip}/passports` → `[{hash(masked), name(masked), nat, count}]`
- Index on `passport_hash` and on `ip`.

**Acceptance**
- The same passport used at 2 or more 거래처 or places appears in 사용 내역 with the correct counts.
- Phase 1 works without a map or GeoIP; the location column can stay empty.

> **မြန်မာ:** Passport တစ်ခုတည်းကို နေရာအများကြီးမှာ သုံးထားလား စစ်ဖို့ tab ပါ။ Phase 1 မှာ table ၂ ခု (사용 내역, 같은 IP의 다른 여권) ပဲ လုပ်ပါ။ `passport_hash` နဲ့ `ip` ကို query လုပ်ရုံ ဖြစ်လို့ လွယ်ပါတယ်။ မြေပုံကတော့ GeoIP DB နဲ့ map library လိုလို့ ခက်ပါတယ်။ ဒါကြောင့် Phase 2 မှာ လုပ်ပါ။ VPN IP ဆိုရင် နေရာ မမှန်နိုင်ပါဘူး။

---

## CR-04 · 거래정보 사용서비스 module tree + 성인 인증 설정

**Where:** 인증거래처관리 › 거래정보 › 사용서비스. The layout follows the current dev screen: numbered rows under each module.

**Requirement**

| Module | Rows |
|---|---|
| KYC Module | 1 OCR (└1-1 2FA, └1-2 화면 설정), 2 NFC (└2-1 PKD), 3 FACE, 4 대한민국 정부 여권인증 (체류자격 인증) |
| Mobile Passport Module | 5 Mobile Passport (└5-1 Email, └5-2 PIN, └5-3 약관 고객사 API로 받기, └5-4 DID, └5-5 Onboarding) |
| Face login Module | 6 얼굴 등록, 수정, 삭제, 찾기 |
| 추가 인증 Module | **7 성인 인증 설정 (new)**: └7-1 ◉ 미성년이면 모달 노출 · 서비스 중지, └7-2 ◉ 서비스 계속 · 결과값에만 미성년 표기 (`adult=false`) |
| 서비스 옵션 card | INFO, VPN, CLOUD, ADMIN (checking it auto-checks CLOUD), WEB, SDK, EXPIRY |

- 7-1 and 7-2 are radio buttons, so only one can be chosen. They are enabled only when row 7 is checked. Default: 7-2 (`flag`).
- Checking row 4 (정부 여권인증) also turns on VISA (체류자격) in the background. VISA is not shown as a separate row.
- Save field: `adultAct: 'stop' | 'flag'` on the tenant service config.

**SDK side (Android / iOS / Web)**
- Do the adult check after OCR → NFC → face. Age = (date of birth from the passport) vs (the adult age for the passport's country, from a server-side config table: `nation_iso3 → age`, with a default age when the country is missing). No admin screen for now.
- `stop`: show the minor modal and end the flow.
- `flag`: continue, and return `adult=false` in the result.

**Acceptance**
- The setting saves per tenant and the SDK behaves according to it.
- The 7-1/7-2 radios are disabled when row 7 is off.

> **မြန်မာ:** Dev screen အတိုင်း module အလိုက် နံပါတ်တပ်ထားတဲ့ tree ပါ။ အသစ်က **7 성인 인증 설정** ဖြစ်ပြီး radio ၂ ခု ပါပါတယ်။ 7-1 က အသက်မပြည့်ရင် modal ပြပြီး service ရပ်ပါတယ်။ 7-2 က service ဆက်လုပ်ပြီး result မှာ `adult=false` ပဲ ပြပါတယ်။ Tenant တစ်ခုချင်းစီမှာ `adultAct` field တစ်ခု သိမ်းရုံပါ။ SDK ၃ ခုလုံးမှာ face စစ်ပြီးမှ အသက်တွက်ရပါမယ်။

---

## CR-05 · (removed)

성인인증관리 menu was dropped from the scope. Country adult ages are a server-side config (see CR-04).

> **မြန်မာ:** 성인인증관리 menu ကို scope ထဲက ဖယ်လိုက်ပါပြီ။ နိုင်ငံအလိုက် အသက်ကို server config မှာပဲ ထားပါ (CR-04 ကြည့်ပါ)။

---

## CR-06 · 약관관리 (new menu)

**Where:** sidebar › 약관관리 (`#/terms`). It is one page in four parts: 약관 목록 (top), the Korean/English editor (bottom left), and 게시 설정 and 버전 기록 (right).

**Requirement**
- **약관 목록:** one row per 약관. Columns: 약관, 구분 (필수/선택), 현재 버전, 시행일, 적용 국가, 언어 count, 상태 and 보기. 언어 shows 한 · 영.
  - 상태 shows 게시 중, plus `vX.Y 예약 · MM-DD` or `vX.Y 초안` when a newer version is pending.
  - 「약관 추가」 (top right) takes a name and 필수/선택, then creates an empty v1.0 draft.
- **Editor (약관 등록, Korean + English only):** edits the version chosen in 버전 기록.
  - Only 2 tabs: 한국어 (shown to users in 대한민국) and English (shown to users in every other country). No other languages are registered. Tabs with no text show a grey dot.
  - Fields: 변경 요약 (shown to users) and 본문 (plain text; a blank line separates articles, and the first line of each article is its title).
  - Buttons in the header: 미리보기 (new tab), 임시 저장, 게시 예약 (drafts); 예약 취소 (scheduled); 새 버전 작성 (copies the live version, shown only when nothing is pending).
  - "한국어 본문을 복사해서 영어 번역 시작" fills an empty English tab with the Korean text.
- **게시 설정:** 시행일, 적용 국가 (전체 / 대한민국 / 해외 / one country), 기존 이용자 재동의 요구, 이메일로 변경 공지 (to 거래처 contacts).
  - Notice start = 시행일 − 7 days, or 30 days when re-consent is required. Show this date under 시행일.
- **버전 기록:** 버전, 시행일, 상태. Clicking a row opens that version in the editor. 「이전 버전과 비교」 shows a line diff with the previous version.
- **Status is computed from dates, not stored:** 초안 (not published) → 예약 (published, 시행일 in the future) → 게시 중 (latest published with 시행일 ≤ today) → 종료 (replaced).
- **Only drafts can be edited.** One pending version (draft or scheduled) per 약관 at a time.
- **게시 예약 checks:** 본문 and 변경 요약 are required in both Korean and English. 시행일 must be ≥ today + 7 days (30 with re-consent) and later than the live version.
- **SDK/Web:** show the 게시 중 version in Korean if the user's country is 대한민국, otherwise in English (regardless of device language). If 재동의 is on, show the consent screen again at the next verification after 시행일.

**Data / API**
- `terms(id, name, required, sort)`
- `terms_version(id, terms_id, ver, eff_date, published, nation, reconsent, notify, created_by, updated_at)`, unique on `(terms_id, ver)`
- `terms_text(version_id, lang, summary, body)`
- `GET /terms/current?nation` (KOR → ko, anything else → en) (for the SDK): the live version of each 약관, with its text
- Notice e-mail job: daily, sends for versions whose notice start is today and `notify = true`
- Consent log: keep `terms_version_id` and `lang` with each verification (needed for re-consent)

**Acceptance**
- After 게시 예약 the version can't be edited. 예약 취소 returns it to 초안.
- On its 시행일 a scheduled version becomes 게시 중 and the old one 종료, without manual work.
- A 시행일 inside the notice period is refused.
- A user whose country is 대한민국 sees Korean; a user from any other country sees English.
- 게시 예약 is refused when the English 본문 or 변경 요약 is empty.

> **မြန်မာ:** 약관 page တစ်ခုတည်းမှာ အပိုင်း ၄ ခု ပါပါတယ်။
> - **약관 목록:** 약관 တစ်ခုချင်းစီရဲ့ 현재 버전၊ 시행일၊ 적용 국가၊ ဘာသာစကား (한 · 영)၊ 상태။
> - **약관 등록:** 한국어 · English tab ၂ ခုပဲ ရှိပါတယ်။ 변경 요약 + 본문 ကို နှစ်ဘာသာလုံး ရေးရပါမယ်။ 대한민국 user → 한국어၊ တခြားနိုင်ငံ user အားလုံး → English ပြပါတယ်။ 초안 (draft) ကိုပဲ ပြင်လို့ရပါတယ်။
> - **게시 설정:** 시행일၊ 적용 국가၊ 재동의 လိုမလား၊ email နဲ့ အသိပေးမလား။ 시행일 မတိုင်ခင် ၇ ရက် (재동의 ဆိုရင် ၃၀ ရက်) ကြိုပြီး အသိပေးရပါမယ်။
> - **버전 기록:** version စာရင်းနဲ့ အရင် version နဲ့ နှိုင်းယှဉ်ခြင်း (diff)။
>
> 상태 (초안 → 예약 → 게시 중 → 종료) ကို DB မှာ မသိမ်းဘဲ ရက်စွဲနဲ့ တွက်ပါ။ ဒါမှ 시행일 ရောက်ရင် အလိုအလျောက် ပြောင်းပါမယ်။ SDK က user ဘာသာစကား မရှိရင် English → ကိုရီးယား အစဉ်နဲ့ ပြပါ။ Table ၃ ခု (`terms`, `terms_version`, `terms_text`) လိုပါတယ်။

---

## CR-07 · Action buttons in the panel header

**Where:** all list/detail split screens (Abusing Monitor 1차, 개발자 센터 관리, etc.)

**Requirement**
- Move 저장, 등록, 초기화, 승인 and similar buttons from the panel bottom to a button row **right under the panel title**, so they are visible without scrolling.
- UI only. No API change.

> **မြန်မာ:** Detail panel အောက်ခြေမှာ ရှိတဲ့ 저장/등록 button တွေကို title အောက်ကို ရွှေ့ပါ။ Scroll မဆွဲဘဲ မြင်ရအောင်ပါ။ UI ပဲ ပြောင်းတာဖြစ်လို့ backend မထိပါ။

---

## Open questions

1. **Image retention (CR-02):** how long are the passport and selfie images kept? This decides whether the face comparison can show images.
2. **GeoIP (CR-03 phase 2):** which GeoIP source, and can it be used commercially?
3. **Adult ages (CR-04):** there is no admin menu, so who confirms the per-country ages in the server config, and who updates them?
4. **약관 text (CR-06):** the text needs legal review. Who registers the real v1.0?

> **မြန်မာ:** မေးခွန်း ၄ ခုကို development မစခင် ဖြေဖို့ လိုပါတယ်။
> 1. ပုံ ဘယ်လောက်ကြာ သိမ်းထားလဲ
> 2. GeoIP ဘာသုံးမလဲ
> 3. နိုင်ငံအလိုက် အသက်ကို ဘယ်သူ အတည်ပြုမလဲ
> 4. 약관 စာသားကို ဘယ်သူ တင်မလဲ
