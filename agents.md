# Quote Sheet Project Guide

## Project summary

This is a small insurance quote-sheet app built with plain HTML, CSS, and JavaScript. The end-of-term quote page contains the primary product/rate data wiring, quote logic, diagnostics, and premium display behavior. Separate plain-HTML pages are used for the new-business workflow and the year-by-year projection.

The main goal is to keep the project **simple, stable, and easy to hand off**. Do not introduce extra files, frameworks, or major refactors unless the user explicitly asks for that.

## Core operating rules

1. **Read the entire HTML file before changing anything.** This project is small enough that understanding the full file is practical and important.
2. **Keep the existing page boundaries.** Do not split embedded CSS/JavaScript into frameworks or additional support files unless the user specifically requests it. The approved pages are `index.html`, `new-quote.html`, `projection.html`, `legacy.html`, `transition-preview.html`, and `transfer.html`.
3. **Prefer minimal edits over rewrites.** Preserve working behavior and patch the actual logic that needs to change.
4. **Do not do speculative cleanup.** Avoid reorganizing large sections just because it seems cleaner.
5. **Protect existing quote behavior.** A small UI tweak can easily break premium logic, rider logic, or warning logic.
6. **When behavior is ambiguous, trust the latest user instruction over older code behavior.**
7. **Explain changes plainly.** The user is not asking for deep technical theory. Be practical and direct.

## User collaboration preferences

* Publish requested app updates for the user to test on the online site unless the user specifically asks for a local preview. The user does not have a convenient local testing workflow and explicitly confirmed this preference on November 16, 2026. Run implementation checks before publishing, then verify the live site.

* Every published app update must automatically advance the shared release version and set the actual release date (local Eastern time) on both quote pages, even if only one calculator changed. Update `APP.VERSION`, `APP.VERSION_DATE`, and the static `metaVersion` fallback in `index.html`, plus the `appVersion` footer in `new-quote.html`, in the same release commit before publishing. Verify both published calculator pages display the matching version and date. Do not wait for the user to request this separately. Version 1.62, dated December 23, 2026, includes the analytics, permanent sharing links, child rider conversion, grouped products, and Custom Protection Plus updates since version 1.61.

* The user often wants a plain-English explanation first, then the actual build/update.
* The user does **not** want long code dumps unless explicitly requested.
* Keep explanations practical and focused on what changed, why it changed, and what to test.
* Preserve the current look and flow unless a redesign is requested.
* Prefer compact UI for daily quoting. Debug-style fields such as base rate, waiver rate, and internal premium breakdowns should stay out of the main line cards unless the user asks to inspect calculation internals.
* Only show effective rate class when it differs from the selected rate class, such as preferred being calculated as non-tobacco because preferred is not available.
* The desktop tab order is intentionally custom for fast entry. It starts with client name, spouse-on-policy checkbox, primary DOB, spouse DOB, then each enabled coverage line in product / coverage / rate class / anniversary order. Spouse DOB stays in the tab order even when spouse coverage is unchecked.

## Project structure

* `index.html` is the end-of-term quote page and the source of truth for end-of-term inputs, rate tables, quote calculations, validations, saved drafts, and projection-data generation. On GitHub Pages only, its early hostname check clears retired app storage and immediately redirects to the Cloudflare root; on Cloudflare it renders the quote app normally.
* `new-quote.html` is the separate new-business quote page. On GitHub Pages it clears retired app storage and immediately redirects to the Cloudflare new-business page.
* `projection.html` is the full-page year-by-year presentation opened from `index.html`. It reads a projection snapshot from `sessionStorage`; it is not a standalone quote calculator.
* `transition-preview.html`, `legacy.html`, and `transfer.html` are retired-page redirect shells. Keep these filenames so existing bookmarks work. They clear app storage only on GitHub Pages, then immediately redirect to the Cloudflare root on either host.
* Each HTML page keeps its own CSS and JavaScript embedded. Preserve this simple structure unless the user requests a broader redesign.

## Phase-three hosting migration

Phase three begins **October 5, 2026**. Cloudflare is the active quote site; GitHub Pages remains enabled to redirect old addresses.

### Live site roles

* Old/public entry address: `https://bbuisson188.github.io/life-quote-app/`
* New quote app: `https://lifequote-d33.pages.dev/`
* The GitHub root redirects immediately to the Cloudflare root, with no countdown or old-site choice.
* The Cloudflare root must continue to display the full quote app from `index.html`.
* Both hosts publish from this repository. Do **not** replace `index.html` or `new-quote.html` with redirect-only markup: that would replace the Cloudflare calculators too. Preserve their hostname-specific redirects and startup guards.
* GitHub `new-quote.html` redirects to Cloudflare `/new-quote.html`. GitHub `projection.html` redirects to the Cloudflare root because its old session snapshot is retired.
* Retired landing, legacy, and transfer pages redirect to the Cloudflare root on either host.
* Query strings and `#share=` fragments survive redirects so end-of-term and new-business shared links reach the matching calculator. Obsolete move/transfer fragments are discarded.

### Retired browser-data deletion

The user approved permanently deleting old GitHub-origin saved quotes rather than retaining a recovery or transfer flow. Deletion runs synchronously before redirecting, only when the hostname is `bbuisson188.github.io`.

* Delete local-storage keys matching `life-quote-history`, `life-quote-history-vN`, `life-quote-history-migrated-vN`, `new-business-quote-history`, and `new-business-quote-history-vN` (case-insensitive; N is digits).
* Delete the session-storage projection snapshot `life-quote-year-projection`.
* Never use `localStorage.clear()` or `sessionStorage.clear()`: GitHub storage shares an origin with other repositories, and unrelated keys must survive.
* Cloudflare saved quotes and projection data are unaffected.
* Cleanup happens only in the browser visiting an updated old page. Browsers that never return, cached older pages, or browsers blocking storage access cannot be remotely cleared.
* Storage errors are logged and do not prevent immediate navigation. Old calculators do not initialize during redirect, preventing their save-history migration from recreating storage.
* The old quote app, move controls, and transfer handshake are retired. No old saved data is copied or uploaded.

### Phase-three verification checklist

After changing the landing or transfer flow, test the published sites rather than relying only on local files:

1. GitHub root/index, transition, legacy, transfer, and projection addresses redirect immediately to the Cloudflare root.
2. GitHub new-business bookmarks redirect immediately to Cloudflare `new-quote.html`.
3. Both types of shared-quote fragments and query strings survive redirects.
4. Using synthetic quotes, verify current/older app storage and the session projection are removed before navigation, while unrelated storage survives.
5. Cleanup does not recreate the old history/migration keys; blocked storage still allows redirect.
6. Cloudflare end-of-term/new-business calculators still render, save/load, and receive shared quotes, with existing Cloudflare data preserved.
7. Retired pages on Cloudflare redirect home without clearing Cloudflare storage.

## Business logic notes gathered from prior work

These rules matter and should be preserved unless the user changes them.

### 1\) Coverage amount interpretation

Coverage selections like `50` mean **$50,000 of coverage**, but the rating math may use that value as **50 units of $1,000**.

Example the user explicitly confirmed:

* For a 45-year-old, non-tobacco, under-$150k band, a rate of `5.6` should calculate as:
* `5.6 \\\* 50 + 75 = 355`
* `355 \\\* 0.095 = 33.73` monthly

So in rating math, `50` may be correct as the multiplier because it represents 50 thousand-dollar units.

### 2\) Health / rate class options

The live app uses rate classes, not a separate health field.

Current class meanings:

* `PP` = Preferred Plus
* `P` = Preferred
* `N` = Non-Tobacco
* `T` = Tobacco

Different product lines allow different rate classes:

* Some products allow `PP`, `P`, `N`, and `T`.
* Some products allow `P`, `N`, and `T`, but not `PP`.
* Some older products may not allow preferred or preferred plus below the coverage threshold described below.

There is no current `Excellent` health path and no separate best-class quote path. If older notes mention `Excellent`, best class, or standard-vs-best branching, treat those notes as stale unless the user explicitly asks to rebuild that behavior.

### 3\) Preferred / preferred plus under $150k

Many product lines do not allow preferred or preferred plus when the insured's total eligible coverage is under **$150,000**.

Important: this threshold is based on the **total coverage for that insured**, not each individual product line by itself.

Example:

* Primary has multiple renewing product lines.
* If the primary's combined eligible coverage is at least 150, preferred / preferred plus may be allowed for products that support it.
* If the primary's combined eligible coverage is under 150, preferred / preferred plus may need to be treated as non-tobacco for the calculation.
* Spouse coverage should be evaluated separately using the spouse's own combined eligible coverage.

If the UI allows a preferred or preferred plus selection below $150,000, the quote logic may auto-adjust to non-tobacco. This is expected behavior for affected products.

### 4\) Auto-adjust warning priority

There is an existing warning/diagnostic for rate-class auto-adjustment when preferred is selected below $150,000 and the system switches to non-tobacco.

That warning should **not** appear as a top-priority sticky warning near the premium summary.

The user asked to remove that top-level warning for:

* primary
* spouse
* base
* riders

It may remain in lower-priority diagnostics if the current codebase still uses it there, but it should not be promoted to the top warning area.

### 5\) Top premium display

The live app currently shows one total quoted premium for the selected billing mode.

Do not add an `Excellent` health quote range, best-class range, or standard-vs-best stacked premium display unless the user explicitly asks for that feature. Older notes about a premium range were from a prior direction and should not be treated as current requirements.

### 6\) Waiver behavior affecting child rider

The user requested this explicit update:

* If a **waiver is added on the primary**, go ahead and **calculate that on the child rider also**.

When reviewing logic, verify whether this is already implemented everywhere premium totals are assembled.

### 7\) Coverage under 15 warning

Coverage under 15 can happen in historic / grandfathered situations.

The app should warn when a line has coverage under 15, because current rules generally do not allow reducing below 15. However, this warning should **not block the quote**, because older in-force policies may still legitimately have lower coverage.

This warning is important, but it is not the same as a missing required input or unavailable rate.

### 8\) Insurance age calculation

Insurance age for these products is intended to use **nearest birthday age at the anniversary date**.

The current implementation may look unusual because it came from workbook-style logic and nearest-birthday age can be messy around half-year boundaries. Do not replace this with a simple attained-age or last-birthday calculation unless the user explicitly asks and verifies the business rule.

Before a line has an anniversary date, its live premium note shows Actual age using completed birthdays as of the browser's local date, when that insured has a valid non-future birth date. This applies to primary and enabled spouse base/rider lines. A valid anniversary restores the existing insurance-age or IBR issue-age note. This fallback is display-only: it does not supply a rating age, generate a premium, or remove missing-anniversary warnings. Invalid birth dates or nonblank invalid anniversaries retain Age pending.

The line-result heading says Live monthly/annual/etc. premium only when that line has a positive calculated premium. Otherwise show one prioritized warning, starting with Anniv date missing (normal capitalization), then an invalid anniversary, missing/invalid DOB, product, coverage, class, and specific rate/rider issues as applicable. Keep the age note alongside it. Update the heading and displayed line premium together as inputs change. Preserve the separate sticky warning and its existing priorities; this compact line heading does not replace or reorder it. Positive quotes below $15k remain quotable with the existing nonblocking warning.

If changing this logic, test dates around:

* exactly six months before a birthday
* just before and just after the half-birthday point
* leap-year birthdays
* anniversary dates close to the insured's birthday

### 9\) Sticky warning area should show quote issues

The user wanted the sticky premium box to show meaningful issues that prevent quoting, including missing required input states such as a missing primary DOB.

In other words:

* If something prevents a quote from being generated, surface it in the sticky premium/warning area.
* But do not surface low-priority informational diagnostics there.
* Coverage under 15 is a meaningful warning but should not block quote calculation.

### 10\) Combined coverage banding

Rate bands are based on combined enabled policy coverage across products and insureds. Manual `IBR` and automated `C4-IBR` / `C5-IBR` coverage are excluded and must not move any other product into a different band. Preferred eligibility remains a separate per-insured calculation.

For the manual `Other` product, the agent can use either one basic cost-per-thousand rate or four fixed manual bands: under $150,000, $150,000 through $249,999, $250,000 through $499,999, and $500,000 or more. The banded rate uses the same combined non-IBR policy coverage. Band thresholds are not editable and additional bands are not currently supported.

On the new-business page, show compact, non-blocking age-based coverage notices using all entered coverage for that insured. PowerTerm's normal minimum is $15,000; its maximum is $300,000 at ages 18–45, $250,000 at ages 46–50, and $150,000 at ages 51 and older. PrecisionTerm's normal minimum is $150,000 at ages 18–45, $100,000 at ages 46–50, and $50,000 at ages 51 and older. These notices do not alter an otherwise available quote; PowerTerm above the rate table's absolute $300,000 ceiling remains unavailable.

The new-business `Very healthy` option always shows the existing best-through-standard estimate range, regardless of coverage amount. A manually selected upgraded class below $150,000 falls back to that insured's standard class with a warning. Specific-class choices are filtered by product and sex, and Class 7 is excluded because it is reserved for child-rider conversions. Each fully quotable insured also shows the expected underwriting requirement from the PowerTerm/PrecisionTerm age-and-amount chart; this is informational and does not change the premium.

## Product-specific notes

### Removed / unavailable option

* `cust-10` is currently absent because specific rates for that product line were not available.
* It should not be reintroduced as a selectable product or calculation path until the user provides the needed rate information or explicitly asks for a placeholder.

### Known product issue from prior work

* `c4-30` previously produced zero quotes due to a logic issue.
* When touching product logic, verify that `c4-30` still calculates correctly and does not return zero when valid inputs exist.

### C4 subsequent rates

The C4 product family includes `C4-10`, `C4-15`, `C4-20`, and `C4-30`. These may be quoted using either:

* original anniversary rates, based on the original policy anniversary date
* subsequent anniversary rates, based on a new anniversary date and the C4 subsequent rate table

All C4 products use the same subsequent rate table.

For subsequent C4 quotes:

* The anniversary field represents the new anniversary date.
* Rate banding uses the combined eligible policy coverage across primary and spouse lines, consistent with original C4 banding. Preferred-class eligibility under $150,000 is still evaluated separately for each insured.
* The UI should keep this option compact and avoid a large redesign.
* The line should show a month/year note like `Level until Jun 2031` when the rate has a level period.
* The main quote line should only show the current subsequent premium. Future-year C4 values belong on the dedicated year-by-year projection page.
* Waiver of premium is not currently available for subsequent C4 rates. If waiver is selected and a C4 line is set to subsequent rates, block that line's quote and show a clear warning instead of silently quoting an incomplete premium.

### C5 / Custom Advantage (PLA-115, 8.07)

The C5 family is separate from C4 and C6. Source: `pla_115 - C5.pdf`, PLA-115 (8.07). All six products are available for primary/spouse base plans and riders, saved drafts, sharing, CRM summaries, and year-by-year projections. Guaranteed maximum rates are excluded.

* Initial terms and issue ages: C5-10 ages 18–70, C5-15 ages 18–65, C5-20 ages 18–60, C5-25 and C5-30 ages 18–45, and C5-35 ages 18–40.
* Initial rates distinguish PP, P, N, and T. Preserve combined policy banding, separate per-insured preferred eligibility, table ratings, modal factors, and the $75 fee on the primary base plan only. Initial waiver rates come from PLA-115 printed page 26; existing primary-age waiver handling and child waiver behavior remain unchanged.
* C5-10, 15, 20, 30, and 35 accept original or subsequent anniversaries. Their named initial terms are level; subsequent premiums use the shared C5 scheduled table, in table-defined blocks through age 69 and annually from age 70 through 94. Normal coverage expires at age 95, not 100.
* C5 subsequent rates require their own table: they differ from C6 V1 at ages 77–94. C5 has no V1/V2 switch.
* Eligible C5 lines can convert independently to DT100 when the first subsequent premium anniversary is at least age 70. The first conversion year retains its coverage and premium; later coverage uses basic annual premium before the policy fee divided by 100, multiplied by the PLA-115 DT100 factor. These age-70–99 factors match the existing C6 factors exactly, not C4's factors. DT100 expires at age 100.
* Subsequent-only C5 quotes with waiver are blocked, like C4. Projections omit unavailable subsequent waiver and mark partial premiums while waiver would otherwise still apply.

C5-25 is intentionally different, and the user approved requiring **original coverage and original anniversary only**. It has no subsequent-basis selector. Do not accept current reduced coverage as original coverage.

* Original coverage stays level for policy years 1–25, then decreases using the exact PLA-115 printed-page-29 issue-age death-benefit factors. Use the printed rows, including the 46-and-later row, rather than interpolating reductions.
* The initial premium stays level until age 65 or for 30 years, whichever is longer. This is not a 25-year premium renewal. The main quote shows that original premium; the projection shows the subsequent coverage and premium changes.
* After that initial premium period, use the separate C5-25 scheduled subsequent table (printed page 27). Multiply its rate by the death-benefit factor and round to the nearest cent **per original $1,000 unit**, then multiply by original coverage units and the table-rating factor. Preserve the applicable policy fee and modal factor.
* Normal C5-25 coverage expires at age 95. DT100 eligibility is evaluated at the first premium renewal, not at the year-26 coverage reduction; conversion retains that renewal year's already-reduced coverage and exact renewal premium.

C5-IBR follows the same practical entry and calculation pattern as automated C4-IBR:

* Enter the current accumulated C5-IBR coverage and the actual number of accepted increases, from 1 through 10. It is available as a rider line, not a base policy.
* Divide current accumulated coverage evenly across the accepted increases. Increases 1 through 4 use the C5-20 rate at issue insurance age; increases 5 through 10 use the C5-20 rate at insurance age on each corresponding anniversary. Increase 5 occurs five years after the original anniversary.
* All automated IBR products (C4-IBR, C5-IBR, C6-IBR, and T.Now-IBR) use combined enabled non-IBR policy coverage across products and both insureds for banding. All IBR coverage is excluded from that total. CST-95 remains included pending verification of any exclusion rule. Preferred eligibility is still evaluated separately for each insured.
* PP, P, N, and T are available according to the C5-20 table and existing per-insured preferred eligibility. No policy fee or discount applies.
* Waiver is not approved on the automated C5-IBR path. Block it and direct the user to manual IBR when waiver must be included.
* C5-IBR is not independently projected on the year-by-year page, matching current C4-IBR behavior.

Verification: all six initial worked examples printed in the book match ($90.55, $39.49, $61.18, $124.42, $385.57, and $55.74 monthly). Boundary checks cover subsequent blocks, age-95/100 expiry, C5-25 issue ages 18/25/35/36/40/45, and existing C4-30/combined-banding/child-waiver behavior.

### TermNow and Custom Advantage (C6) subsequent rates

TermNow and Custom Advantage use scheduled subsequent rates from the PLA-165 rate books. Guaranteed maximum rates are intentionally excluded from the app and must not be quoted or displayed.

* Supported initial terms are 10, 15, 20, 25, 30, and 35 years. The app labels Custom Advantage as `C6` and TermNow as `T.Now`.
* After the initial level term, subsequent rates are level in table-defined blocks before age 70 and change annually beginning at age 70.
* The normal scheduled-rate path expires at age 95.
* The 2018 Version 1 and May 2021 Version 2 scheduled subsequent tables match through age 70 and differ at ages 71 through 94. Custom Advantage initial rates match between books; TermNow initial rates differ and both versions are embedded.
* Version selection is stored per line. For an original-rate line, an original anniversary before July 1, 2015 defaults to Version 1; July 1, 2015 or later defaults to Version 2. This is only a best-guess default. Clicking the version button marks the selection as manual and prevents later automatic overrides. A subsequent-only entry has no original anniversary available, so it retains its existing/default selection until manually changed.
* On the main quote page, the compact heading button appears only when changing versions changes that line's current calculated quote. This includes affected original TermNow cases and subsequent TermNow/C6 cases at ages where the scheduled rates differ.
* On the projection page, the compact heading button appears only when at least one displayed anniversary row differs between versions. It starts with the version selected on the main quote page and recalculates only that line. Do not duplicate V1/V2 product names in the main product dropdown.
* Eligible TermNow and C6 lines can independently convert to DT100 when insurance age at the first subsequent anniversary is at least 70. The first conversion year retains coverage and premium; later coverage uses the separate PLA-165 DT100 face-amount factors and the conversion premium remains level through age 99. The year the insured turns 100 is `Expired`.
* The PLA-165 DT100 factors are shared by both product families and both rate-book versions, but they are not the same factors as the C4 DT100 table.
* Waiver is not calculated on the subsequent or DT100 path. Existing omitted-waiver/partial-total behavior applies when waiver would otherwise still be active.

For original-anniversary entries only, show non-blocking coverage eligibility notices in Quote checks. Determine the threshold using the original issue age of an enabled T.Now or C6 line, but compare it with all enabled base-plan and rider coverage for that insured across every product family. Do not apply these notices to subsequent-anniversary entries, do not include the child rider in the insured's coverage total, and do not promote them to the sticky premium warning.

* T.Now maximum: $300,000 at issue ages 18–45, $250,000 at ages 46–50, and $150,000 at ages 51 and older.
* C6 minimum: $150,000 at issue ages 18–45, $100,000 at ages 46–50, and $50,000 at ages 51 and older.
* These are advisory limits because exceptions can occur; they must never block or alter the quote.

### Year-by-year projection

The `Year-by-year breakdown` button on the end-of-term page opens `projection.html` in a normal full-page browser tab. Projection columns use `Primary` and `Spouse`, never client names. Rows represent each product's anniversary year and continue through the year the insured turns 100.

Projection behavior:

* The breakdown button stays hidden until at least one enabled, supported product line has a valid birth date, anniversary date, coverage amount, and calculable premium. Other incomplete or unsupported lines do not hide it once one eligible line is ready.
* On mobile, the page handles vertical scrolling while the table handles only horizontal scrolling. The anniversary-year column remains sticky for orientation, but header and total columns are not sticky on narrow screens so they cannot overlap or crowd the product columns.
* Each enabled base plan or rider gets its own coverage and selected-mode premium columns. A combined premium total appears at the right when multiple lines are present.
* A line does not show years before its entered anniversary date.
* Unsupported product families remain visible with `Rate unavailable`; unavailable values create a clearly marked partial total instead of silently contributing zero.
* Age 99 is the final in-force premium year. The year the insured turns 100 is shown as `Expired`.
* Waiver premium is removed at age 60. When a post-level-period waiver calculation is intentionally unavailable, the projection marks that line and total as partial.

For original C4 projections, coverage and premium remain level for the product's named 10-, 15-, 20-, or 30-year term and then use the shared C4 subsequent table. For a line entered with a subsequent anniversary, projection begins at that anniversary and does not recreate earlier years. Subsequent rates use their table-defined level duration through age 69 and change annually beginning at age 70.

An eligible C4 line shows `Convert to DT100` beside its plan name when insurance age at the first subsequent anniversary is at least 70. Conversion is independent for each line. The first conversion year keeps the same coverage and premium; later years keep that modal premium level and calculate decreasing coverage from the embedded C4 DT100 face-amount factors using basic annual premium before the $75 policy fee.

### Custom Exchange projection and ART conversion

Custom Exchange uses its original anniversary as policy year 1 and issue insurance age. The embedded death-benefit schedule currently supports issue ages 37 through 70.

* Policy years 1 through 10 keep the original face amount and level base premium.
* Policy year 11 begins the automatic decreasing death benefit using the issue-age column from the Custom Exchange table.
* The base premium and applicable policy fee remain level on the normal decreasing-term path.
* A supported Custom Exchange line shows `Convert to ART` beside its plan name. ART conversion begins in policy year 11.
* On ART, the original face amount remains level and premium changes annually using attained insurance age through age 99.
* ART uses the embedded scheduled annual rate table: `PP`/`P` use the Preferred group, `N` uses Select/NTU, and `T` uses TU. Existing per-insured preferred eligibility still applies.
* ART rate bands use combined eligible policy coverage. Existing table-rating factors and billing-mode factors apply. The $75 annual fee applies only when the converted line is the primary base policy.
* Waiver is not included after ART conversion; when it would otherwise still be active, the projection uses the existing omitted-waiver/partial-total indicator.

### C4 increasing benefit rider

Keep the existing manual `IBR` product available. `C4-IBR` is a separate automated option for old riders whose increases have already stopped.

For C4-IBR:

* Enter the current accumulated IBR coverage and the actual number of accepted increases, from 1 through 10.
* Do not ask for 5% or 10%. The current accumulated coverage is already known, so no coverage projection is needed.
* Do not apply a discount. If a discounted case is encountered later, use the manual IBR option until a verified rule is supplied.
* Use the insured's birth date and the C4-IBR original anniversary date to calculate issue insurance age using the existing nearest-birthday method.
* Increases 1 through 4 use the C4-20 rate at issue insurance age.
* Increases 5 through 10 use the C4-20 rate at insurance age on each corresponding anniversary. Increase number 5 occurs five years after the original anniversary date.
* Divide the current accumulated IBR coverage evenly across the accepted increases for premium calculation.
* C4-IBR uses combined enabled non-IBR policy coverage across products and both insureds for banding, like the other automated IBR products. Do not add any IBR coverage to its own band or to the banding for other products. CST-95 remains included pending verification.
* No policy fee or discount is applied to C4-IBR.
* Waiver is not approved for automated C4-IBR. If waiver is selected, block the C4-IBR line and direct the user to manual IBR when waiver must be included.

### Expandable quote details

Each base or rider line keeps its live modal premium compact by default. A small disclosure arrow in the result area expands calculation details for review, including cost per thousand, insurance age, effective class, insurance birthday, waiver when applicable, policy fee, and annual totals before and after the fee. Do not show separate banding-coverage or coverage-annual fields in this expanded section.

Insurance birthday is six calendar months after that insured's birth date and displays without a year using abbreviated month plus ordinal day, such as `Sept 21st`. If the target month is shorter than the birth-date day, use that month's final valid day.

The sticky premium bar remains compact by default. Show a compact Summary control when either insured has an enabled rider beyond the base plan, the child rider is enabled, or the loaded saved client has multiple options. Expanding it shows compact option cards in saved order, each with its name, separate Primary/Spouse/Child Rider coverage and premiums, and the total with that option's payment frequency. Use bounded card widths on desktop, stacked cards on mobile, and a vertically scrollable summary area for many options. The loaded option uses current calculator values and its editable name, marked In calculator and Unsaved changes when appropriate; other options use their saved inputs recalculated with current logic. A single quote uses Current quote rather than Option 1. Incomplete quotes show an issue and Unavailable instead of a partial price. Summary rendering never saves or replaces calculator inputs. Primary and spouse displayed coverage totals include all of their enabled base plans and riders, including IBR coverage; the child rider is never included in either insured's coverage or premium and appears only as its own separate row. The large combined quoted premium remains unchanged. The expanded state is temporary and resets when clearing, loading, or importing a quote.

### Saved quote updates

Version 1.61, November 16, 2026: both calculators use the compact Saved work heading and Saved locally in this browser note. A Sort by dropdown immediately above the saved-client list offers Recently opened, Last saved, and Name A–Z. Recently opened is the initial default; each page remembers its selection independently in this browser. Loading a client or one of its options updates that client's last-opened timestamp. Clients with no recorded open time fall back to their saved date. Last saved orders newest savedAt first, unaffected by loading; Name A–Z ignores case and puts unnamed clients last. Sorting changes only display order, never the saved records, name-matching save behavior, or a client's option order. Store preferences and open times separately under `${STORAGE_KEY}-list-preferences`; blocked preference storage must not prevent loading or in-session sorting. Keep the longer origin-specific storage explanation out of the saved-work UI; actual browser-origin storage separation remains unchanged.

Saving uses the current client name as the only matching rule. If that name exactly matches a saved draft after trimming outside spaces, update the newest matching entry. If there is no exact match, create a new saved draft. Renaming a loaded quote therefore creates a new entry and leaves the originally loaded draft unchanged.

End-of-term saved-draft headers remain compact, with the client name, saved date/time, and Load, Share, and Delete controls on one non-wrapping row. Header Load and Share always use the first option in the current saved order, including after reordering. Show the expandable Options section only when the client has two or more options; only one client is expanded at a time. For a single quote, omit Option 1 labels and the name field. Show Copy Quote Summary only on the currently loaded client whose name still matches the calculator, outside the options dropdown so it remains accessible when collapsed. Hide it for all other clients and after New quote or an unsaved share import. Existing drafts read as one option without being rewritten on load. Options store complete independent quote snapshots, use default position-based names that may be customized, and can be loaded, reordered, shared individually, or removed. Keep at least one option unless the entire client is deleted.

The existing calculator edits one explicitly loaded option. Save Changes updates only that option; Save as New Option appends a snapshot under the same exact trimmed client name. Renaming the client creates a separate record and preserves the old one. Expanding a saved client does not load it. Copy Quote Summary includes all options in display order, recalculates each with the current logic, and blocks incomplete premiums. It must preserve the active calculator state, omit personal identifying fields, and keep spouse and child coverage separate. These features were introduced on the end-of-term page in version 1.59 and on New Business in version 1.60.

When copying, compare the loaded option's normalized inputs and, for multiple options, its editable name with the saved version. Ignore saved IDs/timestamps and automatic version-default metadata. Matching inputs copy immediately. Unsaved changes open a popup with Copy saved, Copy displayed, and Cancel. Copy displayed replaces only the loaded option in the copied summary; other options remain saved versions. Neither choice writes history or changes the calculator. Cancel must not change the clipboard. Validate whichever source the user chose, so an incomplete displayed quote does not prevent copying a complete saved quote.

Client email summaries are plain text. A single quote uses a short singular introduction without an Option 1 heading or comparison language. Multiple quotes use the option labels, coverage and payment amount, and a short invitation to explore coverage between examples. Use Primary coverage (never Your coverage), Spouse coverage, and Child rider coverage labels. Keep each insured's base/rider coverage combined and show one premium total; do not split product-level coverage or prices. Use client-facing payment frequencies (per month, per year, every 3 months, every 6 months), omit internal product/rate details, keep spouse and child amounts separate, and mention waiver only when premium includes it.

Saved quotes are browser-origin specific: the published site, a directly opened local HTML file, and HTTP previews on different hosts/ports can each have separate sets even in the same browser. Keep the existing history storage key and old record shapes readable; loading older records must not rewrite them into options. Match older numeric IDs as well as string IDs without changing their stored type. Back up quotes exports the existing end-of-term records as JSON; Import quotes merges copies by ID, preserves existing destination records and options, rejects invalid files before writing, and does not copy or upload quotes automatically between origins.

The new-business saved-draft cards use the same compact presentation. Their primary client-name field is the matching key: saving the same nonblank trimmed primary name updates the newest matching draft, while a different or blank name creates a new draft. New-business Share links use the same private 24-hour URL-fragment approach, omit both insured names, ask before loading, and never save an imported quote automatically.

### Fill spouse line from primary

Each enabled spouse line shows a compact paste icon beside its heading only when the corresponding primary line is enabled and has a selected product, positive coverage, valid rate class, and valid anniversary date. Base plan maps to base plan and each rider maps to the rider with the same number.

The button fills spouse fields independently without field-level change tracking:

* Product copies only while the spouse product is still the default `Cust Exch`. When product copies, its original/subsequent basis and V1/V2 selection copy with it.
* Coverage copies only when the spouse value is blank, invalid, zero, or negative.
* Rate class copies only while the spouse class is still the default `N`, and only when the source class is allowed for the spouse product.
* Anniversary copies only when the spouse value is blank or invalid.
* Table rating is never copied.
* The button does not enable or create spouse riders; the matching spouse line must already be enabled.

Removing a primary or spouse rider removes only that selected rider. Any later enabled riders move up one position with all entered values preserved, and their displayed Rider number updates to match the new position.

### Saved-quote sharing

Each saved quote has a compact `Share` icon. The current sharing format supports the complete saved quote: all enabled primary and spouse base/rider lines, waiver selection, child rider and coverage, billing mode, DOBs, rating tables, manual product fields, rate basis, and V1/V2 selections. Old basic-only test links are not kept backward compatible.

* The share link contains a compact, gzip-compressed snapshot in the URL fragment. No database or server-side quote storage is used.
* The quote/client name, saved-quote ID, and saved timestamp are never included.
* Links expire after 24 hours according to the receiving browser's clock.
* Opening a link asks before loading it, removes the fragment from the address bar, leaves the quote name blank, and never saves the imported quote automatically.
* The recipient must enter a local quote name and use the normal Save quote button if they want to retain it.

### CRM text summary

The compact `CRM` button in the end-of-term sticky premium bar copies a plain-text summary of the live quote for pasting into a CRM. It never includes the client/quote name, DOBs, anniversaries, rate classes, table ratings, versions, or calculation details.

When the loaded saved client has multiple options, CRM copies all options in saved order, with each option name above its existing CRM-formatted coverage lines and premium. Separate options with a blank line. Use the same saved-versus-displayed choice as email for unsaved changes, and reject the whole export if any selected option is incomplete. A single quote or unsaved new quote keeps the existing live CRM output without an option heading.

Version 1.59 also has an adjacent envelope button on the end-of-term page with the tooltip `Copy quote summary for email`. It uses the existing saved-client email summary and saved-versus-displayed choice, and is enabled only while working on a saved client. Keep the existing Saved Work `Copy Quote Summary` button as well so the user can compare both locations. Neither button sends email.

* A single line per insured is formatted like `Primary: Cust Exch - 150K` and `Spouse: Cust Exch - 80K`.
* When an insured has multiple enabled lines, the line type is included, such as `Primary Base Plan` or `Primary Rider 1`.
* An enabled child rider gets its own coverage line.
* The final line identifies the selected billing mode, such as `Total monthly premium: $85.21`.
* Export is blocked when any enabled line is incomplete, unavailable, unsupported, missing required waiver premium, or otherwise not fully quotable. A partial or zero total must not be copied.
* Successful clipboard copying briefly changes the icon to a checkmark. If direct clipboard access is unavailable, the app falls back to a manual copy prompt.
* When waiver premium is actually included on an end-of-term line, `(WP)` appears immediately after that product. The child rider is also marked `(WP)` when its waiver premium is included.
* New Business uses the compact CRM text and envelope buttons too. CRM retains one line per insured with product, term, coverage, class or class range, and that insured's separate application premium; it marks products and child riders with `(WP)` when waiver is selected. It does not include a household total, client names, ages, sex, tobacco status, or health wording. Multiple saved options repeat that format under each option name, in saved order.
* New-business birth dates use manual text entry rather than a browser calendar picker. They accept the same flexible formats as the end-of-term page, including `m/d/yy`, hyphen or period separators, and six- or eight-digit entries, then normalize valid dates to `MM/DD/YYYY` on blur.

## Phase two: New Business options and copying, version 1.60

The user approved publication on November 13, 2026, after testing locally. Release version 1.60 includes phase two; both calculators display the release version and date. Keep changes embedded in `new-quote.html`; preserve the end-of-term workflow and all existing rate data and formulas.

The implementation follows these approved requirements:

* Bring over the complete multiple-option workflow: save the first quote under a client, Save as New Option for additional complete snapshots, Save Changes for the loaded option, editable default Option 1/2/etc. names, reorder arrows, and removal. Allow arbitrary coverage amounts and any number of options.
* Each option represents the complete primary-and-spouse proposal, including products, terms, coverage, classes, waiver, child rider, and billing frequency. Keep separate application premiums for each insured.
* Preserve existing saved quotes as readable single quotes without rewriting them merely on load. Keep compact saved-client headers; main Load uses the first option. Show the options section only for multiple options, and expand one client at a time.
* Add compact CRM text and envelope buttons to the top premium bar. Retain a Saved Work email-copy button for comparison with the top button, matching the end-of-term prototype.
* CRM copies all options in order under their option names, retaining the existing New Business CRM formatting and separate application premiums.
* Email copies polished plain text with option names, Primary/Spouse coverage, product term, and each insured's payment amount/frequency. Preserve the Very healthy premium range; specific classes show a single premium. Use concise singular wording without an Option 1 heading for a single quote, and explain that intermediate coverage amounts are available for multiple options. Include a brief final-premium underwriting qualification. Exact final wording remains reviewable when resumed.
* Reuse the Copy saved / Copy displayed / Cancel choice when the loaded option differs from its saved version. Copy displayed substitutes only the loaded option; other options remain saved. Copying never saves or changes the calculator. Validate complete premiums before export and preserve existing new-business calculation behavior.
* The top Summary dropdown shows all saved options in order using compact desktop cards and a scrollable stacked layout on mobile. Each insured's product/term/coverage, child rider, waiver and application premium or range are shown separately. The active option reflects current calculator edits, labeled In calculator and Unsaved changes when appropriate; other cards use saved inputs. A single current quote shows Summary when spouse, child rider or additional products are present. Collapse on load, New quote and share import.

Implementation notes: keep `new-business-quote-history` and legacy record shapes readable. Older dollar-based coverage is normalized only in memory; numeric saved IDs must work. Saving no longer trims history to 25 clients, to avoid dropping older quotes. Header Share uses the first saved option and per-option Share uses that option; all share payloads still omit names and expire after 24 hours. Snapshot evaluation passes billing mode explicitly through the existing pricing functions, without changing the active calculator or its payment mode. Email preserves separate application premiums, includes product terms and any price ranges, and identifies which application includes child coverage. Exact client names are used only for matching saved clients and are omitted from summary exports.

Local verification covered save/edit/rename/reorder/remove, older dollar-based records and numeric IDs without rewriting on load, both email buttons, all-option CRM, saved/displayed/cancel and incomplete quotes, sharing/import without automatic saving, independent payment modes, and layouts at 1440/1024/800/390/320 pixels. All 128 tested pricing scenarios matched the previously published implementation; embedded rate data was unchanged. Test scripts and screenshots are outside the repository in the conversation's visualization directory.

## Change strategy

When asked to make a change:

1. Read the relevant UI inputs and calculation path.
2. Identify all places where the same logic is reused, especially:

   * primary vs spouse
   * base vs rider
   * allowed rate classes by product
   * per-insured coverage threshold for preferred / preferred plus
   * sticky summary vs detailed diagnostics
3. Make the smallest coherent fix.
4. Recheck totals, warnings, and display formatting.

## Testing checklist

After any meaningful quote-logic change, verify at least these cases:

1. **Primary only, valid rate case**

   * Quote appears
   * No false range display

2. **Primary with preferred / preferred plus where allowed**

   * Product dropdown allows only valid classes for that product
   * Preferred / preferred plus calculates when the insured's eligible coverage total supports it
   * Top premium shows one selected-mode total, not a best-class range

3. **Primary + spouse rider**

   * Primary and spouse coverage thresholds are evaluated separately
   * Each insured's line totals contribute to the one top premium total
   * No extra premium numbers appear
4. **Waiver + child rider**

   * If primary waiver triggers child rider waiver handling, confirm it is included correctly
   * Child rider total updates correctly with waiver on and waiver off

5. **Preferred / preferred plus under $150k**

   * Auto-adjust behavior works
   * Low-priority diagnostic may exist if desired
   * No top sticky warning for that auto-adjust
6. **Missing required inputs**

   * Blocking issues appear in the sticky summary area
7. **Removed product**

   * `cust-10` is absent from the UI and logic path
8. **Known product**

   * `c4-30` returns a valid non-zero quote when inputs are valid

9. **Insurance age**

   * Nearest-birthday age matches expected workbook / carrier examples
   * Boundary cases around half-birthdays are checked before changing the formula

## What not to do

* Do not create additional pages or split embedded CSS/JavaScript into support files unless asked.
* Do not rewrite the UI framework.
* Do not rename large sets of variables without a strong reason.
* Do not change wording or layout broadly unless the user requests it.
* Do not assume a warning should be promoted just because it exists in diagnostics.

## First-step expectation for a new agent

When first opening this project:

1. Read `agents.md`.
2. Read all of `index.html` and the full additional HTML page involved in the requested change.
3. Summarize the app's structure and quote flow in plain English.
4. Identify where these likely live in code:

   * top premium display logic
   * rate class eligibility and auto-adjust logic
   * rider total assembly
   * warning prioritization
   * product list/options
5. Only then begin edits.

### Child rider conversion quoting

New Business General health includes Child rider conversion: PowerTerm only, age 25, Class 7 regardless of sex or tobacco use. Default the term to 35 years on selection, but keep it editable. Do not add conversion coverage limits or base-versus-rider restrictions. Omit ordinary new-business underwriting requirements for this selection. Preserve conversion selection through saved options, sharing, CRM/email and summaries. Reference monthly PowerTerm 35-year premiums including the policy fee: $25,000 = $13.02; $50,000 = $20.63; $75,000 = $28.23; $100,000 = $35.84; $125,000 = $43.44. Existing rate-book rounding matches all five; do not change regular quote rounding.

### Grouped product selection and Custom Protection Plus

End-of-term product selection groups C4, C5, T.Now, C6 and C Plus. Show the Term dropdown for grouped products only; IBR is a term option for each family where allowed. Newly selected C4, C5, T.Now and C6 families default to 10 years; C Plus and other grouped families default to 20 years. Keep existing complete product IDs in saved data, shared links, and rate logic. The desktop tab order includes the Term dropdown immediately after Product when present.

C Plus uses PLA-95 (10.02), Custom Protection Plus, from the user's Rate Books folder. Product IDs are `C+-10`, `C+-15`, `C+-20`, `C+-25` and `C+-IBR`. Classes P, N, T, combined non-IBR banding, per-insured preferred eligibility, $75 primary policy fee, and modal factors apply. Follow PLA-95's own high-cent rounding. Source worked first-year monthly examples: 10 = $45.94; 15 = $60.06; 20 = $69.46; 25 = $77.58. Initial rates are on printed pp. 21, 24–26; subsequent scheduled rates on pp. 21, 27; original and subsequent waiver on p. 29. Use scheduled rates only. Waiver uses primary insurance age and insured class, initial and subsequent table periods, ending at 60. Child rider uses existing $6.50/$0.30 rates.

C Plus 10, 15 and 20 quote original or subsequent anniversaries, use the named level initial term, then the table-defined subsequent blocks before 70 and annual rates through 94. C Plus 25 requires original coverage and anniversary; use printed p. 22 death-benefit factors from year 26 and level premium until age 65 or 30 years, whichever is longer; use separate subsequent scheduled annual premiums with nearest-cent adjusted per-original-unit rounding. Normal coverage expires at 95. Follow the existing DT100 workflow at first renewal age 70 or older with PLA-95 p. 31 scheduled factors and the conversion-year coverage/basic premium. C Plus IBR uses the C4 approach with C Plus 20 issue-age rates on increases 1–4, then attained-age rates, no discount by user approval. Use manual IBR for exceptions or waiver. Automated IBR remains unprojected.

Deferred legacy projection review: CST-95 and CST-Banded renewal behavior is 20-year level periods up to age 70, annual renewable thereafter, with decreasing-term conversion offered from age 70. User approved using MLA-919 for both banded 15- and 20-year versions, $50 fee, 15-year minimum $100,000; provided printed pp. 19–21 and 23–25 include annual rates through age 99 and correct prior 20-year rate/waiver gaps. User then explicitly deferred these changes to a later phase, including the legacy rate corrections. No legacy projection or rate changes have been made in this release.
