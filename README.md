# React Middle Point

Explore the area around a group’s midpoint using React and OpenLayers.

**[Open the map](https://quadrantbs.github.io/reactmiddlepoint/)** · [Find Middle Point](https://github.com/quadrantbs/find-middle-point)

## Using the map

Add addresses, set a search radius, and select **Go To Middle Point**. Select a suggestion to locate it on the map. Use **Open In Google Maps** to explore the midpoint or **Clear Addresses** to start again.

## Run locally

```sh
npm ci
npm start
```

The [components](src/components) handle search, map controls, and the list of places. The [hooks](src/hooks) manage geocoding, map features, and recommendations.

Run `npm run build` for a static build. The [Pages workflow](.github/workflows/deploy.yml) builds the app from `main`.
