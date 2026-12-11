# Home pages

A home page is a bundle that Rise-X shows on Home in place of the default home
page. You build it like an app, on `@rise-x/apps-sdk`, and deploy it with type
`home`. It never appears in the apps list. Once deployed, an ecosystem owner
selects it for everyone under **Ecosystem › Home page** in Rise-X settings, or a
person selects it just for themselves.

Needs `@rise-x/apps-sdk` 0.24.0 or later. The canonical reference is the "Home
pages" section of the SDK README (`node_modules/@rise-x/apps-sdk/README.md`).
Read it before writing home page code.

## The rule that shapes everything

**A home page works for every person who opens it.** Home is the first page
people see, and everyone who has the page selected opens it with their own
access: owners and members alike. A dependency grants no access.

- A part that reads platform data renders nothing when the person can't read
  it: a `403`, an `error` from a query hook, or an empty result. Never show an
  error tile or an empty frame in its place.
- Design each part so the page still reads well when it is missing.
- Test as a member, not only as the owner who built it.

## Workflow

The phases are the same as for an app (see `SKILL.md`), with these
differences.

1. **Design.** Hard rule 1 still applies: mock first, implement after explicit
   approval. Ask what each persona needs to see first when they sign in, and
   which data each part reads. For each part, ask who can't read that data and
   what the page shows them then. The mock is one centred column, not the app
   layout: no `AppFrame`, no rail. Draw the home blocks as labelled
   placeholders where they go.
2. **Scaffold.** `npx @rise-x/apps-sdk init <name> --type=home` (add `--pm` and
   `--port` as for an app). `src/App.tsx` starts as the four home blocks inside
   `HomeProvider`, and `src/bootstrap.tsx` seeds the mock apps list. Write
   `APP.md` as for an app.
3. **Implement.** See [Write the page](#write-the-page).
4. **Deploy.** See [Deploy a home page](#deploy-a-home-page).
5. **Wrap up.** Run the steps in `references/build.md` §Wrap-up. In step 2,
   compare with the approved design only: Diana doesn't read a home page, and
   it has no app frame to set to 320 px.

## Write the page

- The root component takes `HomeBundleProps` and renders
  `<HomeProvider {...props}>`. Every home call works only inside it.
- The blocks are `Greeting`, `AskBar` (option: `suggestions`), `Apps`, and
  `RecentApps`. Rise-X renders them, so they match the default home page and
  change without a rebuild. Use any of them, in any order, or none. Don't build
  your own greeting or Ask bar.
- `useHomeApps()` returns the `Apps` block's list for a page that lists apps
  its own way: `{ apps, isLoading, error, search, canAdd, add, open }`. Hide the
  list when `error` is set.
- Your own parts use the rest of the SDK as an app does: dependencies declared
  in `rise-x-app.json`, query hooks, connectors, and `@rise-x/apps-sdk/ui`. For
  work assigned to the person, request `assignedUsers` in `useWorkSearch` over
  the declared flows, and keep the rows whose `assignedUsers` include
  `useShellUser().id`.
- Keep the first render light. Rise-X shows the default home page when the
  bundle doesn't load in 30 seconds or throws while it renders.
- Layout: one centred column. Rise-X scrolls the page and pads it for its top
  bar, so don't add a page scroller or a top padding for the bar.
- Diana doesn't read a home page. Rise-X sends her an app's page only from
  the Ask Diana panel beside an app, and Home has no such panel, so the page
  text and `useDianaViewState` reach her from apps only.
- In an ordinary app, `HomeProvider` throws `NOT_A_HOME_PAGE`. Don't import
  `@rise-x/apps-sdk/home` in an app.

### Seasonal themes

In holiday seasons Rise-X runs a seasonal scene around the home page, as on the
default home page. The scene starts once the page renders `HomeProvider`.

- `useSeason()` returns the running theme, `{ id, parts, colours, moment }`, or
  `null` outside a season or when the person turned Holiday mode off.
- While a theme runs, Rise-X sets `data-season` and the `--season-accent` and
  `--season-lights-<n>` CSS variables around the page. Give each variable a
  fallback, because they are unset the rest of the year.
- `HomeProvider`'s `seasonal` option turns scene parts off, for example
  `seasonal={{ play: false }}`. It can't add a part.
- Spread `seasonalSurface` on the element whose children are cards, so what
  falls settles on them. Spread `seasonalAnchor` on the element Diana's orb
  rises from in the `play` part. The `Apps` and `AskBar` blocks have them already.
- The `Countdown` block shows the time to the theme's moment.

Ask before turning parts off: the person can already turn the whole scene off
with Holiday mode.

## Run it standalone

`pnpm start` runs the page under `createMockShell`. The blocks are plain
stand-ins that show where each block goes, and `useHomeApps()` serves
`fixtures.homeApps`. To preview a theme, pass `fixtures.season`. To see the
real blocks and the scene, ask the user whether to deploy it to test, then
select it for yourself.

## Deploy a home page

Build and zip it as in `references/build.md` §Build and deploy, then deploy
through the Rise-X MCP. The MCP is the only way to deploy a home page: the
Apps UI can't set a type, so a bundle deployed there becomes an app for good.
When the upload can't run, stop and tell the user; don't hand them the zip
for the Apps UI.

1. On the first deploy, call `deploy_app` with `app_type="home"`. Only the
   deploy that creates the app sets its type.
2. On later releases, omit `app_type`. The app keeps its type, and naming the
   other type is refused.
3. To find the page's `id` and current version, call
   `list_apps(app_type="home")`. A plain `list_apps` lists apps only.
4. Tell the user where to select it: **Ecosystem › Home page** in Rise-X
   settings, under **For everyone** (owners) or **Just for you**. These
   settings don't appear in the default ecosystem.

Deploying requires the environment-orchestrator role, as for an app. A home
page shows only to the people who can open it; everyone else gets the default
home page.

## Don'ts

- Don't render `AppFrame`, `AppRail`, or a top bar.
- Don't show an error to a person who can't read a part's data. Hide the part.
- Don't put a flow, asset-type, or agent GUID in source. Declare it in
  `rise-x-app.json`.
- Don't select the page for the ecosystem yourself. Tell the user where to do
  it.
