> For AI agents: the complete documentation index is available at /en/llms.txt, the full documentation bundle is available at /en/llms-full.txt.

# Subtitle Translator Deployment

## System Requirements

- [Node.js 24](https://nodejs.org/) or later (matching the project's `engines`)
- Supports macOS, Windows (including WSL), and Linux

## Local Deployment

Ensure you have [Node.js](https://nodejs.org/) installed.

```shell
# Install dependencies
yarn

# Local Development
yarn dev

# Build and Start
yarn build && npx serve@latest out

# Deploy for a Single Language (builds one UI language only)
node scripts/buildWithLang.js en
node scripts/buildWithLang.js zh
node scripts/buildWithLang.js zh-hant
```

Open [http://localhost:3000](http://localhost:3000) in your browser to see the result.

You can start editing the page by modifying `src/app/[locale]/page.tsx`. The page will auto-update as you edit the file.

## Vercel Deployment

Click the button below to deploy Subtitle Translator to Vercel with one click:

[![Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Frockbenben%2Fsubtitle-translator)

With Vercel, you can quickly host your project, and it automatically handles building and deployment — ideal for users without complex server configuration needs.

## Cloudflare Pages Deployment

Click the button or link below to fork this project, then follow the steps to deploy it on Cloudflare Pages:

👉 [Fork this project](https://github.com/rockbenben/subtitle-translator/fork)

Deployment steps:

1. Log in to [Cloudflare Pages](https://pages.cloudflare.com/)
2. Click **"Create a project"**
3. Connect the GitHub repository you just forked
4. Configure the build and deployment settings:
   - **Build command**: `npm run build`
   - **Build output directory**: `out`
   - **Environment variable**: Add `NODE_VERSION` with the value `22.14.0`
5. Click the deploy button to start building!

🎉 Once completed, you'll be able to access your subtitle translator page!

## Docker Deployment

If you prefer to run the application in a containerized environment, you can use the following methods to run Subtitle Translator via Docker:

```bash
# Pull and run from ghcr.io
docker run -d -p 3000:3000 --name subtitle-translator ghcr.io/rockbenben/subtitle-translator:latest

# Or pull and run from Docker Hub
docker run -d -p 3000:3000 --name subtitle-translator rockben/subtitle-translator:latest
```

Once running, you can access it at [http://localhost:3000](http://localhost:3000).

You can also deploy using a `docker-compose.yml` file:

```yaml
services:
  subtitle-translator:
    image: ghcr.io/rockbenben/subtitle-translator:latest
    container_name: subtitle-translator
    ports:
      - '3000:3000'
    restart: unless-stopped
```

Run the command `docker-compose up -d` to start the service.

:::tip About Volume Mounts and File Saving

- **No volume mount needed**: The application runs entirely client-side inside your web browser. The Docker container stores no translation files on the server.
- **LAN IP access & save prompts**: When accessed over a LAN IP (`http://192.168.x.x:3000`), the browser disables the File System Access API due to insecure context restrictions, hiding the "Export folder" button and falling back to standard downloads. If your browser has "Ask where to save each file before downloading" turned on, it will prompt for every single file.
- **Silent folder saving**: We recommend setting up an HTTPS reverse proxy (or browsing from `localhost` on the host machine) to enable the **📁 Export folder** button in the header. Alternatively, disable the download prompt in your browser settings. See [FAQ → Docker deployment file saving](/en/guide/translation/faq.md#how-are-files-saved-in-docker-deployment-does-mounting-a-volume-work-and-why-does-it-ask-to-save-every-file-on-a-lan-ip).
  :::
