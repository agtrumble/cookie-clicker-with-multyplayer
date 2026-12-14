# Shared Cookies setup

The game itself stays on Netlify. The shared-save backend is a separate Node.js service because a static Netlify site cannot run a persistent `server.js` process.

## 1. Deploy the server

1. Create a separate GitHub repository for this project (or upload this folder to a Node.js host that supports persistent disks).
2. Set the service's root directory to the folder containing `server.js` and `package.json`.
3. Use Node 18 or newer. Build command: `npm install`. Start command: `npm start`.
4. Attach a persistent disk/volume and set `DATA_DIR` to its mounted directory (for example `/var/data`). This is required so shared cookies survive server restarts and redeploys.
5. Set `ALLOWED_ORIGIN` to your Netlify site's exact origin, e.g. `https://your-site.netlify.app`.
6. Deploy and copy the service's public HTTPS URL.

A free service that sleeps may temporarily disconnect; it must still provide persistent disk storage. Do not use ephemeral filesystem storage for this database.

## 2. Connect the Netlify game

Open `shared-cookies-config.js` and replace `https://YOUR-SHARED-COOKIES-SERVER-URL` with the backend's public HTTPS URL. Commit/publish the updated game folder to the SAME Netlify site.

## 3. Rules and behavior

- Each browser has its own anonymous player ID in local storage. Clearing site data changes that ID.
- A player can host at most 2 shared cookies and join at most 6.
- Each shared cookie allows 5 total players, including its host.
- Shared progress is saved on the server; the host does not need to be online.
- Solo progress stays in the original Cookie Clicker save slot. Shared progress uses a separate save slot.
- No chat feature is included.

## Important

This is a community customization of the supplied game files. The original game's header says not to re-host the game. Check the source and hosting terms before publishing or distributing the game itself.
