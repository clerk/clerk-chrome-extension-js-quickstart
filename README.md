<p align="center">
  <a href="https://clerk.com?utm_source=github&utm_medium=owned" target="_blank" rel="noopener noreferrer">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/light-logo.png">
      <img alt="Clerk Logo for light background" src="./assets/dark-logo.png" height="64">
    </picture>
  </a>
  <br />
</p>
<div align="center">
  <h1>
    Clerk and Chrome Extension Quickstart
  </h1>
  <a href="https://www.npmjs.com/package/@clerk/chrome-extension">
    <img alt="Downloads" src="https://img.shields.io/npm/dm/@clerk/chrome-extension" />
  </a>
  <a href="https://discord.com/invite/b5rXHjAg7A">
    <img alt="Discord" src="https://img.shields.io/discord/856971667393609759?color=7389D8&label&logo=discord&logoColor=ffffff" />
  </a>
  <a href="https://x.com/clerk">
    <img alt="Follow Clerk on X" src="https://img.shields.io/twitter/url.svg?label=%40clerkdev&style=social&url=https%3A%2F%2Ftwitter.com%2Fclerkdev" />
  </a>
  <br />
  <br />
  <img alt="Clerk Hero Image" src="./assets/hero.png">
</div>

## Introduction

Clerk is a developer-first authentication and user management solution.It provides pre-built UI components and APIs for sign-in, sign-up, user profile, and organization management. Clerk is designed to be easy to use and customize, and can be dropped into any Chrome Extension application.

This is a Chrome extension demo using `@clerk/chrome-extension` with plain TypeScript. No Chrome extension frameworks (no WXT, Plasmo, CRXJS, etc.). Uses `pnpm build` (esbuild under the hood) to bundle the TypeScript source.

## Project structure

```
src/
  popup.ts              # TypeScript source (bundled to build/popup.js)
build/
  manifest.json         # Chrome extension manifest (Manifest V3)
  popup.html            # Popup page
  popup.css             # Popup styles
  icon*.png             # Icons for Extensions
  popup.js              # Bundled output (gitignored)
  popup.js.map          # Source Maps (gitignored)
.env.example            # Environment variable template
.env                    # Your publishable key (gitignored)
```

Static extension files (`manifest.json`, `popup.html`, `popup.css`) live directly in `build/` and are checked into git. The esbuild config automatically loads `.env`, replaces `process.env.CLERK_PUBLISHABLE_KEY` at build time, and bundles `src/popup.ts` into `build/popup.js`.

> [!IMPORTANT]
> This setup allows for the simplest example for this quickstart. For developing an extension, moving `manifest.json` and `popup.css` out of `build/` to `src/` or another location and then creating/copying/building these files during `pnpm dev` and `pnpm build` is likely preferred. Please don't take the initial project structure as advice on organizing your project.

## Running the template

```bash
git clone https://github.com/clerk/clerk-chrome-extension-js-quickstart
cd clerk-chrome-extension-js-quickstart
```

To run the example locally, you need to:

1. Sign up for a Clerk account at [https://clerk.com](https://dashboard.clerk.com/sign-up?utm_source=readme\&utm_medium=owned\&utm_campaign=chrome-extension\&utm_content=10-24-2023\&utm_term=clerk-chrome-extension-quickstart).

2. Go to the [Clerk dashboard](https://dashboard.clerk.com?utm_source=readme\&utm_medium=owned\&utm_campaign=chrome-extension\&utm_content=10-24-2023\&utm_term=clerk-chrome-extension-quickstart) and create an application. Then:
   1. [Enable the Native API](https://clerk.com/docs/getting-started/quickstart/chrome-extension-js#enable-native-api) on the **Native applications** page.
   2. On your development instance's [**Protections**](https://dashboard.clerk.com/~/protect/protections) page, turn off **Challenge suspicious sign-ups** (or **Bot sign-up protection**, on older applications) and **Require Device Intelligence checks**. Development instances treat the extension as a browser, and it can't run these checks, so sign-ups fail while they're on. See [Turn off bot protection](https://clerk.com/docs/getting-started/quickstart/chrome-extension-js#turn-off-bot-protection).

3. Copy [`.env.example`](./.env.example) to `.env` file, then set the required Clerk environment variables.

4. `pnpm install` the required dependencies. The repo pins pnpm 11, and `pnpm-workspace.yaml` already skips the build scripts that none of the dependencies need.

5. Update `host_permissions` in `build/manifest.json`. Add your Clerk Frontend API domain so the extension can send cookies and authenticate with Clerk. You can get your Frontend API URL from the [API Keys](https://dashboard.clerk.com/~/api-keys) section of the [Clerk Dashboard](https://dashboard.clerk.com/).

   ```json
   "host_permissions": [
     "http://localhost/*",
     "https://your-app-42.clerk.accounts.dev/*"
   ]
   ```

6. `pnpm dev` to start the file watcher.

7. Load the extension in Chrome:
   1. Open `chrome://extensions/`
   2. Enable **Developer mode** (top right)
   3. Click **Load unpacked**
   4. Select the `build/` directory inside this project

8. Optional: keep your extension's ID stable. Without a `key` in its manifest, Chrome bases the extension's CRX ID on the folder it's loaded from. The ID changes if you move the folder or use another computer, which can cause errors with the Clerk integration once you add it to [allowed origins](https://clerk.com/docs/guides/development/deployment/chrome-extension#add-the-extensions-id-to-your-web-apps-allowed-origins). To keep it stable, [generate a public key](https://clerk.com/docs/guides/development/configure-consistent-crx-id#generate-your-keypairs), then add it to `build/manifest.json` as `"key": "<YOUR_PUBLIC_KEY>"`. The rest of that guide uses WXT, so skip it. The Chrome Web Store gives your extension its own key when you first upload it, and it may reject a new item that already has a `key`, so remove `key` from `build/manifest.json` before your first upload. After that, or if you've already uploaded the extension, [copy its public key from the Chrome Developer Dashboard](https://clerk.com/docs/guides/development/configure-consistent-crx-id#copy-the-public-key) and use it instead.

## Build for production

1. In `build/manifest.json`, remove `http://localhost/*` from `host_permissions`, and replace the Frontend API URL with your production instance's Frontend API URL.
2. In `.env`, set `CLERK_PUBLISHABLE_KEY` to your production instance's Publishable Key.
3. Run `pnpm build`.

On your production instance's [**Protections**](https://dashboard.clerk.com/~/protect/protections) page, leave **Challenge suspicious sign-ups** and **Require Device Intelligence checks** on. If you clone your development instance to create your production instance, the clone copies these settings, so turn both back on in production. In production, `<ClerkProvider>` and `createClerkClient()` with `background: true` use the Native API, and neither protection applies to native clients. Because the Native API is public, attackers can also use it to bypass challenge-based protections. See [Native API considerations](https://clerk.com/docs/guides/protect/getting-started#native-api-considerations).

This popup uses a plain `createClerkClient()`, which has its own session and doesn't use the Native API in production. Sign-up from it against a production instance with both protections on hasn't been tested, so test sign-up against your production instance before release. Don't turn the protections off in production.

For the remaining steps, including adding your extension's ID to your production instance's `allowed_origins`, see [Deploy a Chrome Extension to production](https://clerk.com/docs/guides/development/deployment/chrome-extension). The guide uses WXT, so skip its WXT-specific steps.

## Learn more

To learn more about Clerk and Chrome Extensions, check out the following resources:

* [Quickstart: Get started with JS Chrome Extension and Clerk](https://clerk.com/docs/getting-started/quickstart/chrome-extension-js?utm_source=readme\&utm_medium=owned\&utm_campaign=chrome-extension\&utm_content=10-24-2023\&utm_term=clerk-chrome-extension-quickstart)
* [Clerk Documentation](https://clerk.com/docs?utm_source=readme\&utm_medium=owned\&utm_campaign=chrome-extension\&utm_content=10-24-2023\&utm_term=clerk-chrome-extension-quickstart)
* [Chrome Extensions](https://developer.chrome.com/docs/extensions)

## Found an issue or want to leave feedback

Feel free to create a support thread on our [Discord](https://clerk.com/discord). Our support team will be happy to assist you in the `#support` channel.

## Connect with us

You can discuss ideas, ask questions, and meet others from the community in our [Discord](https://discord.com/invite/b5rXHjAg7A).

If you prefer, you can also find support through our [X account](https://x.com/clerk), or you can [email](mailto:support@clerk.dev) us!
