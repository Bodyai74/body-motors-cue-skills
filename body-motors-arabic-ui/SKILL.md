---
name: body-motors-arabic-ui
description: Arabic RTL UI rules for Body Motors, direction, colors, font, mobile tap targets, Arabic error messages, and the no-visible-English rule. Read before writing or reviewing any component a visitor sees.
---

# Body Motors: Arabic UI rules

The site is Arabic first, mobile first, and looks like a car marketplace. Visitors are Egyptian buyers and car owners. If a screen feels like a generic dashboard, it's wrong.

## Direction and language

- The document is Arabic and RTL: `<html lang="ar" dir="rtl">`. Never hardcode `dir="ltr"` on a page except inside a single Latin-only input (a phone number, a VIN, an email).
- Use Tailwind logical utilities so RTL works without mirroring classes by hand: `ms-*` / `me-*`, `ps-*` / `pe-*`, `text-start` / `text-end`, `start-0` / `end-0`, `border-s` / `border-e`.
- Wrong: `ml-4`, `text-left`, `left-0`, `flex-row-reverse` sprinkled to fake RTL.
- Right: `ms-4`, `text-start`, `start-0`.
- Icons that point somewhere must flip: chevrons, arrows, "next" carets. Use `rtl:rotate-180` or a mirrored variant. A logo, a clock, or a car icon does not flip.
- Numbers: Latin digits (0–9) with thousands separators, `1,250,000`, not Arabic-Indic digits. Prices get the currency word after the number: `850,000 جنيه`.
- Brand and model names stay as the world writes them: `Toyota`, `Corolla`, `MG`, `BYD`. Don't transliterate them into Arabic.

## No visible English

Every string a visitor can read is Arabic. That includes:

- Buttons and links, headings, labels, placeholders, helper text.
- Empty states: `مفيش عربيات في الفلتر ده`.
- Loading text: `بنجهزلك النتائج…`, not `Loading...`.
- Errors, toasts, and confirm dialogs.
- `alt` text on images and `aria-label` on icon-only buttons: `aria-label="اقفل"`, not `aria-label="close"`.
- The page `<title>` and the browser tab.
- Email or notification copy the site sends.

Exceptions: brand and model names, a URL, a phone number, a code the user typed. If you can't find the Arabic for something, ask, don't ship English.

Tone is Egyptian colloquial, short, friendly. Existing copy to match:

- `اطلب عربيتك وإحنا ندور لك`
- `قيد المراجعة`
- `تحب تبدأ إزاي؟`
- `عايز أشتري عربية` / `عايز أعرض عربيتي`
- `اسأل عن العربية دي`
- `كلمنا على واتساب`

## Identity

- Two brand colors: turquoise (primary) and coral (accent). Read the existing tokens from the stylesheet (`client/src/index.css` or the Tailwind theme) and use them. Never introduce a new hex, a new gradient, or a third accent color.
- Use the tokens by name, not by value: `bg-primary`, `text-primary-foreground`, `bg-accent`. If you need a shade that doesn't exist, ask before adding it.
- Surfaces stay neutral and calm; turquoise for primary actions and active states, coral sparingly for one thing per screen (a badge, a CTA, a highlight). Two coral buttons on one screen is one too many.
- Font: an Arabic web font already loaded by the project (Cairo or Tajawal). Don't add a second family, don't add a paid font.
- Card radius, shadows and spacing come from the existing components. Don't invent a parallel style.

## Mobile first

Most visitors are on a phone, often a mid-range Android on a slow connection.

- Tap targets at least 44×44 px, with real spacing between them. A 32 px icon button is a miss.
- Body text at least 16 px; form inputs at least 16 px so iOS doesn't zoom on focus.
- Primary action reachable with one thumb; sticky bottom action bars must not cover the last card, pad the list.
- Filters and long lists open in a drawer or sheet on mobile, never a squeezed inline row.
- Test at 360 px wide before calling it done. Then 390, then desktop.
- Images: `loading="lazy"`, fixed aspect ratio (4:3 for car cards) so the layout doesn't jump, and a skeleton while loading.

## Forms

- Labels above the field, Arabic, always visible, not placeholder-only.
- Required fields marked in Arabic (`مطلوب`), and the error sits under the field that failed.
- Phone input: `inputMode="tel"`, accepts `01xxxxxxxxx`, `+201xxxxxxxxx`, and spaces. Show the accepted shape in helper text: `مثال: 01012345678`.
- Price input: numeric keyboard, separators shown while typing, no `e` or `-`.
- Validate on submit and on blur, not on every keystroke.
- Success message says what happened next: `تم إرسال طلبك، هنكلمك على واتساب`.

## Error and empty states

Never show a raw error, a stack trace, an English status code, or a blank screen.

```
تعذر تحميل الإعلانات. جرب تاني.
زرار: إعادة المحاولة
```

For a server failure add the WhatsApp fallback already used on the site (`كلمنا على واتساب`). Keep the technical detail in the console, not on the screen.

Empty states say what to do next, with a button:

```
مفيش عربيات في الفلتر ده
جرّب تشيل فلتر أو اتنين، أو اطلب عربيتك وإحنا ندور لك.
زرار: اطلب عربيتك
```

## Copy hygiene

- One idea per sentence. No exclamation marks stacked, no marketing shouting.
- Don't translate English idioms literally (`Submit`, `Sign up free!`, `Learn more`).
- Keep the project's own words: the request page is `اطلب عربيتك`, the sell path is `عايز أعرض عربيتي`, the admin area is `لوحة التحكم`.

## Before you open the PR: checklist

- [ ] `dir="rtl"` and `lang="ar"` hold on every page you touched.
- [ ] No visible English anywhere, including toasts, `alt`, `aria-label`, and the tab title.
- [ ] No physical `left` / `right` / `ml` / `mr` utilities added; logical ones only.
- [ ] Only existing color tokens used; no new hex.
- [ ] Checked at 360 px, 390 px and desktop.
- [ ] Every tap target ≥ 44 px; nothing cut off or overlapped by the WhatsApp button or a sticky bar.
- [ ] Every error path shows an Arabic sentence with a next step.
- [ ] Screenshots of the mobile view attached to the PR.
