# Nuxt Minimal Starter

Look at the [Nuxt documentation](https://nuxt.com/docs/getting-started/introduction) to learn more.

## Setup

Make sure to install dependencies:

```bash
# npm
npm install

# pnpm
pnpm install

# yarn
yarn install

# bun
bun install
```

## Development Server

Start the development server on `http://localhost:3000`:

```bash
# npm
npm run dev

# pnpm
pnpm dev

# yarn
yarn dev

# bun
bun run dev
```

## Production

Build the application for production:

```bash
# npm
npm run build

# pnpm
pnpm build

# yarn
yarn build

# bun
bun run build
```

Locally preview production build:

```bash
# npm
npm run preview

# pnpm
pnpm preview

# yarn
yarn preview

# bun
bun run preview
```

Check out the [deployment documentation](https://nuxt.com/docs/getting-started/deployment) for more information.

## Events calendar

The `/events` page displays the community Google Calendar in agenda view using
Chicago time. Organizers can update events in Google Calendar.

Set `NUXT_PUBLIC_EVENTS_CALENDAR_ID` to the Calendar ID from Google Calendar’s
**Settings → Integrate calendar**. Use a calendar intended for public viewing
with event details visible to signed-out visitors. For local development, put
the variable in `.env`. For production, configure it in Amplify before building
the site. Check `/events` in a signed-out browser after deployment.

## Deployment

AWS Amplify Hosting serves [chicagolandhomebrew.com](https://chicagolandhomebrew.com/) from the `main` branch. A merge into `main` automatically starts a production deployment.

1. Make homepage changes on a branch, run `npm run build` locally, and open a pull request against `main`.
2. Wait for the required GitHub checks to pass and for the repository owner to review and approve the changes. The owner merges the pull request when it is ready to go live.
3. After merging, the owner checks that the `main` deployment succeeded in Amplify and verifies the affected pages on the production site. If the deployment fails, check the build logs in Amplify.

Amplify pull request previews are currently disabled. Contributors can work locally and open pull requests with GitHub access alone.
