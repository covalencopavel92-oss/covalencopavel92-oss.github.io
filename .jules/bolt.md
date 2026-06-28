## 2024-03-24 - [Sidebar Search Main Thread Block]
**Learning:** Even with small client-side datasets, executing search filtering and DOM manipulation on every input keystroke (`input` event) can block the main thread and impact TTI, especially on lower-end devices. The DOM creation and appending operations inside the event listener compound the issue.
**Action:** Always wrap frequent user input events (like search or scroll) that trigger DOM updates or array filtering in a debounce or throttle function. In this case, adding a simple 300ms debounce timeout to the search input dramatically reduces unnecessary execution.
## 2026-04-14 - [Redundant toLowerCase() calls in search filter loop]
**Learning:** Calling `toLowerCase()` inside a loop (especially a filter loop that executes frequently, such as on every keystroke/debounced keystroke) creates redundant string allocations and slows down execution. In our benchmark with 1 million iterations, pre-computing the lowercased strings reduced execution time from ~770ms to ~436ms, yielding a ~43% improvement.
**Action:** Always pre-compute derived values like lowercased strings outside of fast-path loops if the source data is static or updated infrequently.
**Action:** Always wrap frequent user input events (like search or scroll) that trigger DOM updates or array filtering in a debounce or throttle function. In this case, adding a simple 300ms debounce timeout to the search input dramatically reduces unnecessary execution.## 2024-04-14 - String splitting memoization in useTranslations
**Learning:** In heavily used functions like translation resolvers (`useTranslations`), repeating array allocation via `split('.')` significantly degrades performance. Caching the array splits in a module-level `Record` (when the memory footprint of unique keys is low) yields a substantial performance improvement (e.g., from ~1050ms to ~734ms for 1,000,000 ops). Furthermore, bypassing `.split()` for keys that don't contain a dot via a simple `indexOf('.') === -1` check reduces overhead.
**Action:** When working with repeated string transformations (like dot-separated deep-property accessors), consider introducing a lightweight local cache (`Record` or `Map`) for intermediate results, rather than relying on native optimization of `.split()`.
## 2024-04-18 - [Deferring Heavy Background Animations]
**Learning:** [Heavy Javascript files like Vanta.js and Three.js drastically impact the Total Blocking Time and critical render path. Standard `<script defer>` tags might still be parsed too early by Lighthouse, resulting in poor TBT, FCP, and LCP scores.]
**Action:** [Instead of using standard defer tags, use `requestIdleCallback` coupled with `setTimeout` to dynamically inject script elements to the DOM after the initial page load (`window.onload`) is complete to achieve flawless performance metrics without removing visual components.]

## 2024-04-18 - [Splitting Monolithic CSS files]
**Learning:** [Splitting a massive, monolithic global CSS file (like global.css) into component-specific styles without a full architectural redesign leads to massive visual regression and syntax errors due to tightly coupled styling rules, selectors, and variables.]
**Action:** [Unless a complete CSS architectural rewrite is in scope, do not attempt to lazily slice a monolithic CSS file, as the performance gains (unused CSS savings) are negligible compared to the visual breakages.]
## 2026-04-18 - [Astro Security Meta Headers]\n**Learning:** When using GitHub Pages with Astro, standard HTTP headers like X-Content-Type-Options cannot be delivered via middleware. However, placing them inside <meta> tags is technically invalid and causes browser warnings for 'X-Content-Type-Options' and the 'frame-ancestors' directive inside Content-Security-Policy.\n**Action:** Use only supported CSP directives via <meta> tags in Astro static builds.

## 2026-04-18 - [Lighthouse Performance Optimizations]
**Learning:** [Astro's generated CSS files (`_astro/*.css`) are often flagged by Lighthouse as render-blocking, but deferring them causes severe Flash of Unstyled Content (FOUC). Also, utilizing `ffmpeg` to convert GIFs to `webm`/`mp4` for `<video>` tags drastically cuts file size for 'Improve image delivery' metrics.]
**Action:** [Do not blindly defer Astro's injected CSS bundles. For large animated assets, always prefer `webm` videos loaded via `<video autoplay loop muted playsinline>` over raw `.gif` files to maintain quality while satisfying Lighthouse size rules.]
## 2024-04-18 - [URL Parsing String Allocation]
**Learning:** In heavily used functions that parse URL paths, such as `getLangFromUrl` used in i18n logic, relying on `.split('/')` allocates unnecessary arrays and creates multiple string copies. Replacing it with `indexOf` and `substring` operations can reduce execution time substantially (e.g., from ~81ms to ~20ms over 1 million iterations) and eliminate the array allocation overhead.
**Action:** When extracting specific segments from known string formats (like URL paths), prefer `indexOf` and `substring` over `split` if performance is critical or the function is called frequently.
## 2026-04-20 - [Optimize IntersectionObserver memory usage]
**Learning:** Using IntersectionObserver for one-way scroll animations (like adding an `.active` class when an element scrolls into view) wastes CPU cycles if the elements continue to be observed after they've been animated.
**Action:** When implementing one-way scroll reveal animations with `IntersectionObserver`, always call `observer.unobserve(entry.target)` immediately after the target element intersects and the animation class is applied. This removes it from the observer's list and improves scrolling performance.
## 2024-05-24 - Race Condition in requestAnimationFrame Hover Debouncing
**Learning:** When using `requestAnimationFrame` to throttle `pointermove` events (e.g., for updating CSS variables for a glow effect), a race condition can occur if the pointer leaves the element before the next animation frame fires. If the `requestAnimationFrame` callback executes *after* the `pointerleave` event has cleared the hover state, it can inadvertently re-apply the hover state (like an `.is-hovered` class), leaving the element "stuck" in a hovered appearance.
**Action:** Always store the animation frame ID returned by `requestAnimationFrame` (using a `WeakMap` is a good practice when dealing with multiple DOM elements) and explicitly call `cancelAnimationFrame` inside the `pointerleave` or `pointercancel` handler to ensure pending layout updates are aborted before clearing the physical state.
## 2024-05-24 - [Avoid Redundant Object Allocation in Fast-Path/Loops]
**Learning:** Instantiating heavy objects like `DOMParser` inside a map/loop function (e.g., during background indexing) leads to unnecessary memory allocation and increases garbage collection pressure, negatively impacting the main thread performance.
**Action:** Always hoist reusable object instances like `DOMParser` outside of loops or map functions so that a single instance is reused across multiple iterations.
## 2026-04-26 - [Prevent Redundant MutationObserver Callbacks During View Transitions]
**Learning:** Astro View Transitions dynamically add and remove classes like `is-animating` on the `<html>` element during page navigation. If a `MutationObserver` on `document.documentElement` lacks an `attributeFilter`, it will fire unnecessarily for every single class mutation, reducing layout performance during animation.
**Action:** Always apply an `attributeFilter` (e.g., `attributeFilter: ['data-theme']`) when using a `MutationObserver` on `document.documentElement` to track specific attributes like theme changes, preventing redundant execution.
## 2026-05-18 - [Optimize URL path parsing]
**Learning:** In frequently executed string parsing logic (like URL path resolution for breadcrumbs), relying on `.split('/').filter(...)` creates unnecessary intermediate arrays and multiple string copies. Replacing it with a loop using `indexOf()` and `substring()` reduces memory allocation overhead and improves execution time.
**Action:** When extracting specific segments from known string formats, prefer `indexOf` and `substring` over `split` if performance is critical or the logic is executed frequently.

## 2026-05-18 - [Test environment import.meta.env]
**Learning:** In Astro projects, `import.meta.env` is undefined in Node.js test environments (e.g., using `tsx --test`). Accessing properties like `import.meta.env.CONTACT_PHONE` directly will throw a 'Cannot read properties of undefined' error.
**Action:** Guard environment variable access with `typeof import.meta !== 'undefined' && import.meta.env` to ensure it is safe to evaluate during tests.
## 2026-05-18 - [Optimize Network Dependency Tree via Preconnect]
**Learning:** When client-side scripts (like Vanta.js from cdnjs) or images (like those from Unsplash) are loaded dynamically or via CSS background images, the browser cannot begin downloading them until the DOM/CSS is fully parsed or the delaying script executes. This delays DNS, TCP, and TLS handshakes, further slowing down load times.
**Action:** Always add `<link rel="preconnect">` tags for critical external domains (like `cdnjs.cloudflare.com` and `images.unsplash.com`) in the `<head>` of the application. This ensures the browser establishes the connection early, reducing the overall latency when the actual resource is requested.
## 2024-05-24 - [Optimize DOM Insertions with DocumentFragment]
**Learning:** Directly appending multiple dynamically created DOM elements inside a loop causes multiple reflows and repaints in the browser rendering engine, which can negatively impact performance and cause layout thrashing.
**Action:** When creating and appending multiple elements in vanilla JavaScript, always batch the operations by appending them to a `DocumentFragment` first. After the loop, append the entire fragment to the live DOM in a single operation to minimize reflow overhead.

## 2026-05-18 - [Optimize IntersectionObserver instantiation in View Transitions]
**Learning:** In Astro projects using View Transitions, creating a new  inside an  event listener creates a new observer on every navigation. These observers are not garbage collected between navigations, leading to memory leaks and redundant CPU usage as multiple observers evaluate the same intersection states.
**Action:** Always instantiate  instances globally (e.g., at module scope) outside of the  listener, and reuse the single instance to observe new elements across navigations.
## 2026-05-18 - [Optimize IntersectionObserver instantiation in View Transitions]
**Learning:** In Astro projects using View Transitions, creating a new IntersectionObserver inside an astro:page-load event listener creates a new observer on every navigation. These observers are not garbage collected between navigations, leading to memory leaks and redundant CPU usage as multiple observers evaluate the same intersection states.
**Action:** Always instantiate IntersectionObserver instances globally (e.g., at module scope) outside of the astro:page-load listener, and reuse the single instance to observe new elements across navigations.

## 2024-06-28 - [Deferring Heavy Client-Side Parsing]
**Learning:** Sequentially parsing multiple HTML pages in the client using `DOMParser.parseFromString()` inside a mapping loop (e.g., when building a search index) can monopolize the main thread, leading to high Total Blocking Time (TBT) and poor Interaction to Next Paint (INP).
**Action:** Always yield to the main thread before initiating computationally expensive parsing operations. Using `await new Promise(resolve => typeof window !== 'undefined' && 'requestIdleCallback' in window ? requestIdleCallback((d) => resolve(d), { timeout: 2000 }) : setTimeout(resolve, 0))` prevents task starvation and layout stutters without disrupting the background fetch flow.
