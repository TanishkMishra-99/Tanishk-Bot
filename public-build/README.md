# Tanishk Bot — publicly retrievable deployment build

Origin: https://tanishkbot-f4stxaus.manus.space/

This folder was recovered from the files publicly served by the deployed site. It contains the HTML entry point and the compiled JavaScript/CSS bundles.

Important limitation: the original editable project source (for example, the original React/TypeScript component files, package manifest, configuration, and server-side source) is not publicly exposed by this deployment. The JavaScript bundle is production-compiled/minified output, not the original source tree. The public site also did not expose usable source maps or a downloadable project archive.

The bundle references the site's runtime endpoint `/api/trpc`; any private server implementation and secrets are not included.

The GitHub Pages preview disables sign-in redirects and its chat button because the required backend is not part of this build. The landing page is available as a static preview; chat functionality is not.
