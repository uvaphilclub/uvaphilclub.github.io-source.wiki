# Overview 
There are two repositories for this site: 

https://github.com/uvaphilclub/uvaphilclub.github.io-source which is where you do all your work and 

https://github.com/uvaphilclub/uvaphilclub.github.io which is where the production files are deployed. 

https://github.com/uvaphilclub/uvaphilclub.github.io uses [GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages) to take the compiled production files and serve them into a site at [uvaphilclub.github.io](https://uvaphilclub.github.io/)

# Pushing Code 
Pushing to the source repository is just like using git normally. 

Deploying your changes with 
`npm run deploy` is an alias for

`gatsby build && gh-pages -d public -b main --repo https://github.com/uvaphilclub/uvaphilclub.github.io`

 which builds the production files and then uses gh-pages to push the built files to the deployment repository. Since the deployment repository is in the form `<organization_name>.github.io`, GitHub automatically uses GitHub actions to take the files and update the site, so you don't need to do anything. 

Additionally, because the `npm run deploy` simply pushes the most recent production files from your machine, this means that the deployment repository can end up 'ahead' of the source code repository if you do not also push your changes to the source repository.

# Authentication 
The previous webmaster will add you to the uvaphilclub organization and give you permissions to push directly

# Trouble Shooting
Sometimes the build system won't detect changes you make, resulting in your changes being visible on the dev build but not the production build. For example, this has happened when only editing global.scss. To force a complete rebuild, `npm run clean` to delete the current production build, then `npm run deploy` to build and push again.