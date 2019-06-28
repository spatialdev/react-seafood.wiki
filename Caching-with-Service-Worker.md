Below are dev notes for creating a custom Service Worker template for caching Seafoodfest web app assets.

__1. Register the Service Worker__

src/index.js calls registerServiceWorker()

By default, this is commented out when scaffolding a React app with create-react-app CLI.

__2. Update registerServiceWorker.js__

In src/registerServiceWorker.js, update the register function such that the load event will generate a sw.js file instead of the default service-worker.js file after doing a build. 

In this solution we made the following changes:
````
//const swUrl = `${process.env.PUBLIC_URL}/service-worker.js`;
const swUrl = `${process.env.PUBLIC_URL}/sw.js`;
````

__3. Create service worker template file__

Added src/sw.js with the following:

````
const workboxBuild = require('workbox-build');
// NOTE: This should be run *AFTER* all your assets are built
const buildSW = () => {
  // This will return a Promise
  return workboxBuild.injectManifest({
    swSrc: 'src/sw-template.js', // this is your sw template file
    swDest: 'build/sw.js', // this will be created in the build step
    globDirectory: 'build',
    globPatterns: [
      '**\/*.{js,css,html,png}',
    ]
  }).then(({count, size, warnings}) => {
    // Optionally, log any warnings and details.
    warnings.forEach(console.warn);
    console.log(`${count} files will be precached, totaling ${size} bytes.`);
  });
}
buildSW();
````

__4. Create service worker build file__

