# SHADE COMMONS — INDIA (Backend + Frontend)

This version fixes the GitHub Pages `Request failed` problem by making the frontend API URL configurable.

## Recommended deployment

Deploy the whole repository as one Node web service on Render. In that setup the frontend and `server.js` share the same origin, so `public/config.js` can remain:

```js
window.SHADE_API_BASE = "";
```

The server provides:
- `/api/health`
- `/api/shade`
- `/api/search`
- `/api/reverse`
- `/api/route`

The app uses OpenStreetMap/Overpass for mapped candidates, Photon/Nominatim for place search/reverse geocoding, and Valhalla for pedestrian routing.

## GitHub

1. Create a new GitHub repository.
2. Upload the contents of this folder, including `server.js`, `package.json`, `render.yaml`, and the `public` folder.
3. Commit to `main`.

## Render

1. Create a new Web Service.
2. Connect the GitHub repository.
3. Runtime: Node.
4. Build command: leave empty.
5. Start command: `npm start`.
6. Deploy.
7. Open the deployed URL and test `/api/health`.

Expected health response contains:
`"ok": true`

## If you insist on GitHub Pages frontend

You can keep the `public` frontend on GitHub Pages, but the Node backend must run somewhere else.

After deploying the backend, edit `public/config.js`:

```js
window.SHADE_API_BASE = "https://YOUR-BACKEND.onrender.com";
```

Then push the updated frontend to GitHub Pages.

Do NOT put a secret API key in `config.js`. This project does not require a secret API key for its default public OSM/Overpass/Valhalla services.

## Accuracy

An OSM-mapped object is a mapped candidate, not automatically field-verified shade. OSM coverage varies by area. Walking distance/time are routing estimates and are not guaranteed real-time travel times.
