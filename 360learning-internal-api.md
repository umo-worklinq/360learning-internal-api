# 360Learning internal API: a field guide

A library of the calls the 360Learning admin UI makes behind the scenes, collected while running a real academy with an AI agent (Claude Code). Use it to automate work the public API can't do yet: courses, activities, questions, translations, paths, certificates, branding and front pages.

> **Read this first**
> - **Unsupported.** These endpoints are not documented by 360Learning. They can change or break at any time without notice.
> - **Terms of use.** Calling undocumented endpoints may breach your agreement with 360Learning. Check before you use them.
> - **It acts as you.** Every call runs with your own admin rights, and the LMS records the change as yours. The public API's scopes don't apply.
> - **Changes are live at once.** There is no draft or release step for most content.
> - **When the official MCP server or public API covers a task, use that instead.**

Last checked: December 2026. Shared as-is, with no warranty.

---

## 1. Public API vs internal API

| | Public API (v2) | Internal API |
|---|---|---|
| Base URL | `https://app.360learning.com/api/v2` | `https://<your-academy-domain>/api/...` |
| Authentication | OAuth 2.0 client credentials | Your logged-in browser session (cookie) |
| Acts as | A service account | You, with your full admin rights |
| Permissions | Scopes granted per credential | Everything you can click in the admin UI |
| Documented | Yes: [360learning.readme.io](https://360learning.readme.io) | No |
| Stability | Versioned, supported | Can change any time |

What the public API can't do (at the time of writing, depending on the scopes your credential gets): create or edit courses and their activities, paths and certificates, and set branding or front-page layouts. That is what this library covers.

## 2. Authentication

The internal API answers only to a logged-in session.

**Recommended pattern** (no password ever passes through your scripts or your AI):
1. You log in yourself, once, in a real browser window your script opens with a dedicated browser profile (for example with Playwright, `launch_persistent_context`). Your normal company sign-in (SSO) works as usual.
2. The script waits until an API call answers with JSON, then stores the session cookies in a file **outside** your project folder and outside any synced or shared folder.
3. On `401` or `403`, the script reopens the same profile headless. If your identity provider still knows you, a fresh session comes back without any input. If not, you log in again.
4. Your scripts read the cookie file and send it. They never print it. If you work with an AI agent, it must never see the cookie.

The admin UI renews its own session with `POST /api/auth/sessions/refresh`; a call can return `401 session_needs_to_be_refreshed` until it does.

**Headers that work:**
```
Accept: application/json, text/plain, */*
X-Requested-With: XMLHttpRequest
Referer: https://<your-academy-domain>/
Content-Type: application/json        (on writes)
Cookie: <the stored session cookies>
```

**Reads vs writes.** GET is a read. Three POST calls are also reads: `POST /api/courses` (course list), `POST /api/courses/widgets` and `POST /api/medias/widgets`. Every other POST, PUT, PATCH or DELETE changes something.

## 3. Safe-use rules (strongly recommended)

1. A human approves each write: show what will change, where, with which values, then send.
2. Read the object back after every write and compare it with what was approved.
3. One change per call. Test a new kind of write on a test course or test group first.
4. No unattended bulk loops over endpoints you haven't tested.
5. Keep a log of every call (method, path, result), never of headers or cookies.
6. Learn new endpoints from a browser recording (a HAR file from the developer tools) of the action in the admin UI. Never guess paths. A HAR file contains your live session: read it only for paths and field names, and delete it when you're done.

---

## 4. Endpoint reference

Placeholders: `{groupId}`, `{courseId}`, `{sheetId}`, `{questionId}`, `{pathId}`, `{outlineId}`, `{lang}` (for example `da`).

### 4.1 Courses

| Method | Path | Purpose | Body / response |
|---|---|---|---|
| POST | `/api/courses` | List all courses (a read, despite POST) | `{}` → `[{ _id, name, group, skills, modifiedAt, ... }]` |
| POST | `/api/courses/widgets` | Course summary cards (read) | `{ ids: [courseId...] }` → map by id; `elements` is a count, e.g. `{ sheets: 1 }` |
| GET | `/api/courses/{courseId}?mode=edit` | Course with its activity list | `elements: [{ collection: "sheets" \| "questions", _id, name, isValid, translations }]` in course order, plus `name`, `description` (HTML), `skills[]`, `image`, `group`, `currentVersion`. `mode=play` gives the same shape |
| POST | `/api/courses/create` | Create an empty course | `{ type: "native", group: "<groupId>" }` → 201 `{ _id }` |
| PUT | `/api/courses/{courseId}` | Set one course field | One field per call, each with `isValid: true`: `{ name }`, `{ description }` (HTML), `{ presentationType: "slideshow" }`, `{ skills: [tagId...] }` (replaces the list), `{ image: null }` or `{ image: { self: "<mediaId>", type: "custom" } }` |
| PUT | `/api/courses/{courseId}` | Set the activity list | `{ elements: [{ _id, collection }], isValid }`. **Replaces the whole list**: leaving an activity out removes it from the course |

- `{ name }` renames the course in its source language only; other languages go through the translation calls (4.4).
- A new course is published but sits in no catalogue, so learners don't see it until you add it to one.

### 4.2 Text activities ("sheets")

In the internal API a text activity is a **sheet**. A course holds an ordered `elements[]` list of references to sheets and questions.

| Method | Path | Purpose | Body / response |
|---|---|---|---|
| GET | `/api/courses/{courseId}/sheets/{sheetId}` | One activity, as the editor sees it | `{ _id, name, body (HTML), isValid, createdFor (courseId), media, referencedMedias, skills, translations, modifiedAt }` |
| GET | `/api/sheets/{sheetId}` | One activity, as the learner sees it | `name`, `body`, `createdFor`, `modifiedAt` |
| GET | `/api/sheets/mine?course={courseId}` | All sheets you can reuse (the "add existing activity" picker) | `[{ _id, name, createdFor, createdForName, authorName, isValid, skills }]`. Can be large |
| POST | `/api/courses/{courseId}/sheets` | Create an empty sheet at a position | `{ index }` (0-based) → 201 `{ sheetId }`. The new sheet is invalid until filled |
| PATCH | `/api/courses/{courseId}/sheets/{sheetId}` | Edit a sheet | `{ name, isValid: true }` or `{ body, isValid: true }` → `{}` |
| PATCH | `/api/courses/{courseId}/duplicateActivities` | Copy activities into a course | `{ index, activities: [{ _id, name, collection }] }` → `{ duplicatedActivities: [...] }`, named `[copy] ...` |
| GET | `/api/medias/get/images/{mediaId}` | An image embedded in a body | `<img data-id=...>` in `body` points here |

**Recipe: read every activity of a course.** GET the course with `mode=edit`, then GET `/api/courses/{courseId}/sheets/{id}` for each `elements[]` entry whose `collection` is `sheets` (and `/questions/{id}` for questions).

**Recipe: add a text activity.** `POST .../sheets { index }` → `PATCH .../sheets/{id} { name, isValid: true }` → `PATCH .../sheets/{id} { body, isValid: true }` → read back.

**Body HTML** written in the editor's own style renders correctly:
- paragraphs `<p class="paragraph">`;
- lists `<ul class="ul ul-depth-1">` and `<ol class="ol" start="1">`;
- tables `<table class="table">` with `<td class="table-cell"><p class="paragraph">…</p></td>`.

**Linking ("copy with link").** Put the same activity id in a second course's `elements` list (`PUT /api/courses/{courseId}` with the current list plus `{ _id, collection }`). Editing it anywhere changes it everywhere, and its translations are shared too. To unlink, PUT the list without it.

### 4.3 Questions

Questions are course elements with `collection: "questions"`.

| Method | Path | Purpose | Body / response |
|---|---|---|---|
| GET | `/api/courses/{courseId}/questions/{questionId}` | One question, as the editor sees it | `{ _id, name (the question text), qtype, answers: [{ label, valid? }], correction (HTML), translations, skills, isValid }`. `valid: true` marks a correct answer |
| GET | `/api/questions/mine?course={courseId}` | Reusable questions (the picker) | `[{ _id, name, qtype, createdFor, createdForName, authorName }]` |
| POST | `/api/courses/{courseId}/questions` | Create an empty question | `{ qtype, index }` → 201 `{ questionId }` |
| PATCH | `/api/courses/{courseId}/questions/{questionId}` | Edit a question | One field group per call: `{ name, isValid }`, `{ answers, isValid }`, `{ correction, isValid }` |

- `qtype` values: `questionSingleSelection`, `questionMC`, `questionTF`, `questionArea`, `questionOrder`, `questionLinker`, `questionScreencastDemo`, `questionGap`, `questionPollOpen`, `questionOpen`.
- Single choice and multiple choice are well tested. Other types may carry extra fields: record one first.
- **Screencast demo:** create with `qtype: "questionScreencastDemo"`, then PATCH `{ name }`, `{ description }` (HTML), `{ assessorType: "tutors" }`, `{ correction }`.
- To delete a question or sheet from a course, PUT the course's `elements` list without it.

### 4.4 Translations

| Method | Path | Purpose | Body / notes |
|---|---|---|---|
| GET | `/api/courses/{courseId}?mode=translate` | Course with all translations | `translations: [{ lang, name, description }]`, `translationsLangs: [{ lang, translators, published }]`, and `elements[].translations.{lang}` |
| PUT | `/api/courses/{courseId}/translationsLangs/{lang}` | Add a language to a course | `{}` → `{ lang, translators: [], published: false }` |
| PUT | `/api/courses/{courseId}/autoTranslate/{lang}` | Machine-translate the whole course | `{}`. **Overwrites** every activity in that language |
| PUT | `/api/translations/courses/{courseId}/updateTranslations` | Course name or description | `{ lang, translations: { name } }` or `{ lang, translations: { description } }` |
| PUT | `/api/translations/sheets/{sheetId}/updateTranslations` | Text activity | `{ lang, translations: { name \| body } }`, one field per call |
| PUT | `/api/translations/questions/{questionId}/updateTranslations` | Question | `{ lang, translations: { name \| description \| correction \| answers } }`, one field per call. `answers: [{ label }]` in the same order as the source, without `valid` |
| POST | `/api/courses/{courseId}/translationPublish/{lang}` | Publish or unpublish a language | `{ published: true \| false }` |

Send UTF-8 request bodies, or accented characters break.

### 4.5 Paths

| Method | Path | Purpose | Body / response |
|---|---|---|---|
| POST | `/api/paths/create` | Create an empty path | `{}` → 201 `{ _id }`. Starts as `name: "Untitled"`, `isDraft: true`, `linear: true` |
| GET | `/api/paths/{pathId}/detailed` | Path as the editor sees it | `name`, `description`, `linear`, `mandatoryReplay`, `skills`, `steps`, `certificateOutlineId`, `isDraft` |
| PUT | `/api/paths/{pathId}` | Path settings | **Full object every time**: `{ defaultLang, sourceLang, isOffline, linear, mandatoryReplay, name, sendAutomatedReminders, skills, description (HTML), displayClassroomMessages }` |
| PUT | `/api/paths/{pathId}/steps` | Set the steps, in order (replaces the list) | `{ steps: [{ type: "course", courseId, options: { showCorrection: "onAnswer", showForum: "onAnswer" } }, …, { type: "assessment", assessmentId, options: { isExamination, minScore: null }, isPositioningQuiz: false }] }` |
| POST | `/api/paths/{pathId}/assessmentOutlines` | Create a final assessment | `{ assessorsType: "instructors", groupId, name, scoreMode: "yesNo", assessorInstructions, learnerInstructions }` → 201 with `_id` |
| GET | `/api/paths/{pathId}/assessmentOutlines/{id}` | One assessment | |
| PUT | `/api/paths/{pathId}/certificateOutline` | Attach a certificate | `{ certificateOutlineId }` |
| GET | `/api/paths/{pathId}/certificateOutline` | Attached certificate | |
| GET | `/api/paths/containingCertificateOutline?certificateOutlineId=` | Paths using a certificate | |
| DELETE | `/api/paths/{pathId}` | Delete a path | `{}` |

**Recipe: a path with courses, a final assessment and a certificate** (order matters):
1. `POST paths/create`
2. `PUT paths/{id}` (settings)
3. `POST paths/{id}/assessmentOutlines`
4. `PUT paths/{id}/steps` with the courses only
5. `PUT paths/{id}/certificateOutline`
6. `PUT paths/{id}/steps` with the courses plus the assessment

`PUT steps` with an examination assessment returns **500** while no certificate is attached, so attach the certificate first. Empty courses can be steps. A path is visible to learners only once it's in a catalogue.

### 4.6 Certificate outlines

| Method | Path | Purpose | Body / response |
|---|---|---|---|
| POST | `/api/stats/certifications/outlinesOverview` | List outlines (a read) | `{ usersFilters }` |
| GET | `/api/certification/outlines/{outlineId}` | One outline | `title`, `subtitle`, `bodyHtml`, `backgroundImageId`, `logoImageId`, `validityPeriod`, wordings, `translations` |
| POST | `/api/certification/outlines/{outlineId}/duplicate` | Copy an outline | `{ title }` → 201 `{}`. The new id isn't returned: find it via `outlinesOverview` |
| PUT | `/api/certification/outlines/{outlineId}` | Edit, source language | Full object: `certificationAuthority, description, groupId, title, subtitle, bodyHtml, backgroundImageId, defaultLang, sourceLang, logoImageId, validityPeriod, validityPeriodWording, referenceNumberWording, authenticityVerificationUrlWording` |
| PATCH | `/api/certification/outlines/{outlineId}/translations/{lang}` | Edit a translation | One field per call: `title`, `subtitle`, `bodyHtml`, `validityPeriodWording`, `referenceNumberWording`, `authenticityVerificationUrlWording` |
| DELETE | `/api/certification/outlines/{outlineId}` | Delete an outline | `{}` |

The easiest way to a new certificate is to duplicate a good one and edit the copy.

### 4.7 Tags (skills)

| Method | Path | Purpose | Body / response |
|---|---|---|---|
| GET | `/api/legacySkills/translated` | List all tags | `[{ _id, name, isMain }]` |
| POST | `/api/legacySkills/create` | Create a tag | `{ name, isMain: false }` → 201 `{ _id }` |

### 4.8 Images

| Method | Path | Purpose | Body / response |
|---|---|---|---|
| POST | `/api/medias/upload?uid=uploader-<uuid>` | Upload an image | multipart form: `downloadable`, `lang`, `types: image`, `upload` (the file), `source: { collection: "courses", _id, groupId }` → `{ _id }` |

Use the returned id as a course image (`{ image: { self: "<mediaId>", type: "custom" } }`).

### 4.9 Group branding and front page

| Method | Path | Purpose | Body / notes |
|---|---|---|---|
| GET | `/api/brandCustomizations/{groupId}` | Group colours | `{ colors: { primary, menuBackground, myWorkBackground, platformBackground } }` |
| PATCH | `/api/brandCustomizations/{groupId}` | Set group colours | `{ colors: { ... } }`. Only the keys sent change |
| GET | `/api/groups/{groupId}` | Group, including `favicon`, `logo`, `banner`, `bgImage` | More fields than the public `GET groups/{id}` |
| PUT | `/api/groups/{groupId}` | Set the favicon | `{ "favicon": "<imageId>" }`, or `null` to clear |
| GET | `/api/layoutConfigurations/groupHome/{groupId}` | A group's home layout | `_id`, `groupId`, `widgetIds`, `widgets[]`, `translationsLangs` |
| GET | `/api/layoutConfigurations/editor/groupHome/{groupId}` | The layout as the editor sees it | Same shape |
| POST | `/api/layoutConfigurations/groupHome` | Create a home layout | `{ groupId, defaultLang, sourceLang, translationsLangs, widgetIds }` |
| PUT | `/api/layoutConfigurations/{layoutId}` | Update the layout (widget order, languages) | `{ defaultLang, sourceLang, translationsLangs, widgetIds }` |
| POST | `/api/layoutConfigurations/widget/section` | Add a section widget | `{ type }`, e.g. `leaderboardSection`, `learningNeedsSection` |
| POST | `/api/layoutConfigurations/widget/curatedCatalog` | Add a curated course list | `title`, `sort`, `mode`, `filters` |
| PUT | `/api/layoutConfigurations/widget/curatedCatalog/{widgetId}` | Edit a curated course list | `title`, `translations`, `sort` (e.g. `ascendingName`), `mode` (e.g. `dynamic`), `filters` (e.g. `{ type: "skills", skillIds: [...] }`) |

The course list on a group's front page is a **curated catalogue widget with a filter**, typically by tag. To show a customer's courses, give them a shared tag and filter the widget by it.

The public API also takes `bannerImageId` on `PATCH /api/v2/groups/{id}`.

### 4.10 User custom fields

| Method | Path | Purpose | Body / notes |
|---|---|---|---|
| GET | `/api/customFields/users` | User custom fields with their allowed values | `[{ _id, name, normalizedName, type, authorizedValues }]` |
| GET | `/api/customFields/customValues/users/customFields/{fieldId}/group/{groupId}` | Which users have each value | `[{ value, targetIds: [userId...] }]` |
| PATCH | `/api/customFields/users/{fieldId}/group/{groupId}` | Add an allowed value | `{ "newValue": "<value>", "type": "string" }` |

The public API lists custom fields but not their allowed values.

### 4.11 Calls that look harmless but aren't

- **Preview** creates a real attempt as you, completed at 100 %, so it shows up in your statistics:
  - `POST /api/attempts/start { contextKey: { type: "free" }, course }`
  - `PUT /api/attempts/close/{attemptId}`
  - `GET /api/attempts/{attemptId}`
- **`autoTranslate`** overwrites existing translations.
- **`PUT /api/courses/{courseId}` with `elements`**, and **`PUT /api/paths/{pathId}/steps`**, replace the whole list.

### 4.12 Seen but not explored

- `GET /api/enterprise/enterpriseFlags/group/{id}` and `POST /api/features/computeActiveFeatures/forGroup/{id}`: feature flags.
- `POST /api/groups/hierarchy/children` and `GET /api/groups/{id}/withDescendants`: the group tree.
- `GET /api/workspace/externalPlatforms` and `GET /api/integration/connectors/enabled`: integrations.

---

## 5. Using this with an AI agent

Put this file in your agent's project folder, and give it rules like these:
- Use the public API or the 360Learning MCP server when they cover the task. Use the internal API only for what they can't do.
- Always say which API you used.
- Show a plan and wait for a human's yes before any write. Approval for one write doesn't cover the next.
- Read back after every write and report whether it matches.
- Never read, print or log the session cookie.
- Don't guess new endpoints. Ask for a browser recording of the action instead.
