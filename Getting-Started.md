## Prerequisites

- a GitHub account
- a Cloudflare account (free plan is enough for this usage)
- 15 minutes of time
- [Optional] a domain if you want to use custom domain (via CNAME)

## Steps
1. Fork [this repo](https://github.com/lyc8503/onedrive-cf-index-ng) to your own account. *(Maybe btw give it a star before forking? :3)*

   <img src="https://github.com/lyc8503/onedrive-cf-index-ng/assets/36782264/e327ac9d-2e0b-4111-be6c-0ea5028d9a6e" alt="fork" width="1024"/>

   You can leave all the options as default, change the repo name if you want.

   <img src="https://github.com/lyc8503/onedrive-cf-index-ng/assets/36782264/dc3e2e94-623c-47d5-a52f-04b2cec1d4d5" alt="options" width="1024"/>

2. Edit `config/site.config.js` and modify the options to your need. TODO: doc

3. Login into your cloudflare, navigate to `Workers & Pages - Overview` and create a new application.

   <img src="https://github.com/lyc8503/onedrive-cf-index-ng/assets/36782264/54221ad7-9d9e-4de7-8fdf-56e24db719e1" alt="cloudflare" width="1024"/>

   Choose `Pages` and click on `Connect to Git` button.

   <img src="https://github.com/lyc8503/onedrive-cf-index-ng/assets/36782264/efa3419e-3e84-48eb-992a-5b9120e7233e" alt="pages" width="1024"/>
   
   Connect your GitHub account to Cloudflare via OAuth and grant permissions on your forked repo. Choose your forked repo to continue.

   <img src="https://github.com/lyc8503/onedrive-cf-index-ng/assets/36782264/31e02e1b-50c9-4bd0-b335-0ace3b09a168" alt="git" width="1024"/>
   
   Choose `Next.js` framework preset and leave other options as default, click on `Save and Deploy`.
   
   <img src="https://github.com/lyc8503/onedrive-cf-index-ng/assets/36782264/528644e7-cc8f-4f07-9f41-6c9db2117684" alt="git" width="1024"/>
   
   Wait for the building process to finish, should finish in ~2min. Then click on `Continue to project`.
   
   <img src="https://github.com/lyc8503/onedrive-cf-index-ng/assets/36782264/6d5e73ff-9184-420c-89ef-fbabb2e71e21" alt="git" width="1024"/>

   Now visiting the domain provided by Cloudflare (`xxx.pages.dev`) should return something like `Error: Could not access built-in Node.js modules. Please make sure that your Cloudflare Pages project has the 'nodejs_compat' compatibility flag set.`
   
   So let's continue to do that.

4. Change settings and bind KV storage



   

   
