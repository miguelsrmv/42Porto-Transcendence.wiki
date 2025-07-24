## 1. What is a Single-Page Application (SPA)?


A Single-Page Application (SPA) is a modern web application architecture where the user interacts with a single HTML page for the entire session. Instead of loading new pages from the server for each navigation action, an SPA dynamically rewrites the content of the current page.


| Traditional Multi-Page App (MPA) | Our Single-Page App (SPA) |

| :--- | :--- |

| 1. User clicks a link. | 1. User clicks a link. |

| 2. Browser sends a request to the server. | 2. JavaScript intercepts the click. |

| 3. Server sends back a **brand new HTML file**. | 3. JavaScript fetches **only the necessary data/template**. |

| 4. The browser reloads entirely, displaying the new page. | 4. JavaScript updates the URL (without reloading) and injects the new content into the existing page. |


For our project, this approach provides a fluid, desktop-like experience, which is ideal for a game application. Transitions between the main menu, settings, and game pages are fast and seamless.


## 2. Core Components of Our SPA Implementation


Our SPA is built using vanilla TypeScript, relying on a few key modules to manage navigation and content rendering.


### The Entry Point (`app.ts`)


Everything begins when the initial HTML document is loaded. The `app.ts` file listens for this event and initializes our router, which takes control of the application's flow from that point on.


```typescript

// --- File: app.ts ---


import { initializeRouter } from './core/router.js';


/**

 * Initializes routing when the DOM content is fully loaded.

 */

document.addEventListener('DOMContentLoaded', () => {

  initializeRouter();

});

```


### The Router (`router.ts`)


This is the brain of our navigation system. It maps URL hash fragments (like `#main-menu-page`) to specific feature modules.


-   **`routes` object**: A map connecting a URL string to the JavaScript module that should handle it.

-   **`handleRouteChange()`**: The main function that orchestrates view loading and initialization based on the current URL.


```typescript

// --- File: core/router.ts ---


// ... imports for landingPageModule, mainMenuModule, etc.


export const routes: { [key: string]: FeatureModule } = {

  'landing-page': landingPageModule,

  'main-menu-page': mainMenuModule,

  'local-match-page': localPlayModule,

  // ... other routes

};


async function handleRouteChange(): Promise<void> {

  // Get the view name from the URL hash

  let viewName = window.location.hash.substring(1) || 'landing-page';

  

  // ... route guarding logic ...


  try {

    // 1. Load the HTML content for the view

    loadView(viewName);

  } catch (error) {

    // ... error handling ...

  }


  // 2. Find the corresponding module for the view

  const featureModule = routes[viewName];


  if (featureModule) {

    // 3. Execute the page-specific JavaScript

    featureModule.initializeView();

  }

}

```


### The View Loader (`viewLoader.ts`)


This module is responsible for the "dynamic content rewriting." It uses HTML `<template>` tags to hold the structure of each view.


> **Why `<template>` tags?** The content inside a `<template>` tag is inert—it is not rendered by the browser and its scripts are not executed until it is explicitly cloned and inserted into the main document. This makes it a perfect, lightweight way to store view templates in a single HTML file.


The `loadView` function finds the correct template, clones its content, and injects it into our main application container (`<div id="app">`).


```typescript

// --- File: core/viewLoader.ts ---


export function loadView(viewName: string) {

  const templateId = getTemplateId(viewName); // e.g., 'main-menu-template'


  const templateHost = document.getElementById('app');

  const templateBlock = document.getElementById(templateId) as HTMLTemplateElement;


  if (!templateHost || !templateBlock) {

    // ... error handling ...

  }


  // Replace the content of the <div id="app"> with the template's content

  templateHost.replaceChildren(templateBlock.content.cloneNode(true));


  // Adjust header and footer for the new view

  adjustHeader(viewName);

  adjustFooter(viewName);

}

```


## 3. The User Journey: From Click to New View


Let's trace the full sequence of events when a user clicks the "Settings" button from the main menu.


**Step 1: The User Clicks a Link**

The link is a standard `<a>` tag but with a `data-target` attribute that our router looks for.


```html

<!-- From a template like main-menu-template -->

<a href="#" data-target="settings-page" id="settings-button">

  <!-- Button content -->

</a>

```


**Step 2: The Router Intercepts the Click**

The global click listener in `router.ts` catches this event, prevents the default page reload, and calls our `navigate` function.


```typescript

// --- File: core/router.ts ---


const handleLinkClick = (event: MouseEvent): void => {

  const target = event.target as HTMLElement;

  const anchor = target.closest('a[data-target]');


  if (anchor) {

    event.preventDefault(); // Stop the browser from following the href

    const viewName = anchor.getAttribute('data-target');

    if (viewName) {

      navigate(viewName); // "settings-page"

    }

  }

};

```


**Step 3: The URL is Updated with the History API**

The `navigate` function uses `history.pushState` to change the URL in the browser's address bar without triggering a page reload. This also creates a new entry in the browser's session history, so the back button will work as expected.


```typescript

// --- File: core/router.ts ---


export function navigate(viewName: string): void {

  const url = `#${viewName}`;

  history.pushState({ view: viewName }, '', url);


  // Manually trigger the route handling

  handleRouteChange();

}

```


**Step 4: The View is Loaded and Initialized**

`handleRouteChange` is called. It runs the logic described above:

1.  It calls `loadView('settings-page')`.

2.  `loadView` finds the `<template id="settings-template">`, clones it, and injects it into `<div id="app">`.

3.  `handleRouteChange` then looks up `'settings-page'` in its `routes` object and calls `settingsModule.initializeView()`.


**Step 5: Page-Specific Logic Runs**

The `initializeView` function within `features/settings/settings.ts` now executes. It sets up event listeners for the settings form, creates the avatar selection loop, and handles other logic specific *only* to the settings page.


## 4. Route Guarding and Browser History


Our router handles two other critical aspects of modern web applications.


### Handling Back/Forward Buttons

The router listens for the `popstate` event, which fires when the user uses the browser's back or forward buttons. When this happens, `handleRouteChange` is called again, ensuring the view correctly syncs with the URL.


```typescript

// --- File: core/router.ts ---

window.addEventListener('popstate', handlePopState);

```


### Client-Side Route Guards

Our router also performs a basic authorization check. Before loading a protected view (like `settings-page` or `friends-page`), it verifies if the user is logged in. If not, it redirects them to an error page.


> **Important Note:** This client-side check is for a better User Experience (UX). It provides immediate feedback. However, **all sensitive API endpoints must be protected on the server-side**. A malicious user could bypass this client-side check.


```typescript

// --- File: core/router.ts ---

async function handleRouteChange(): Promise<void> {

  // ...

  // Checks if user is authorized to visit page

  if (

    viewName !== 'landing-page' &&

    viewName !== 'main-menu-page'

    // ... other public routes

  ) {

    const loggedInStatus = await userIsLoggedIn();

    if (!loggedInStatus) {

      viewName = 'error-page'; // Force a redirect

      window.localStorage.clear();

    }

  }

  // ... continue loading the viewName (which might now be 'error-page')

}

```


## 5. Conclusion


By combining a hash-based router, the HTML `<template>` element, and the History API, we have successfully implemented a fast and robust Single-Page Application without relying on a large external framework. This architecture gives us full control over the rendering pipeline and user navigation, resulting in a responsive and modern user experience.


