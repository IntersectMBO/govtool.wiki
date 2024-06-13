# Abstract
GovTool platform contains 3 applications which images are:

# Dockerfiles
[GovTool Frontend](https://github.com/IntersectMBO/govtool/blob/develop/govtool/frontend/Dockerfile)
Build arguments are:
```sh
VITE_BASE_URL #Backend API Url
VITE_GTM_ID #ID for the GTM
VITE_NETWORK_FLAG #Flag that specifies the network
VITE_SENTRY_DSN #Sentry DSn
NPMRC_TOKEN #NPMRC Token needed for installing the private packages
VITE_USERSNAP_SPACE_API_KEY #Usersnap space api key
VITE_IS_PROPOSAL_DISCUSSION_FORUM_ENABLED #Feature flag for enabling the PDF Pillar
```
All arguments except `NPMRC_TOKEN` are passed directly to the frontend application which is built on top of [vite](https://vitejs.dev/), hence there is a need of prefixing them with a `VITE_` keyword.

[GovTool Backend](https://github.com/IntersectMBO/govtool/blob/develop/govtool/backend/Dockerfile)

[Metadata Validation Service](https://github.com/IntersectMBO/govtool/blob/develop/govtool/metadata-validation/Dockerfile)
