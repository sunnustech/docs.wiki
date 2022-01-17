The app source is hosted on a [private repo][app-repo]. See [Admin
Page](Admin#Manage-Repo-Access) for access instructions.

* [Minimum requirements](#Minimum-requirements)
* [Getting started](#Getting-started)
  * [Mac](#Mac)
  * [Windows](#Windows)

## Minimum requirements

- A [Github][github] account
- An [Expo][expo] account
- [node][node] **v16**
- [yarn][yarn] **v1**
- [git][git]
- A physical iOS/Android device with [Expo Go][expo-go] installed
- `secrets.json` (get it from a project member)

_Instructions on how to install these can be found
[here](Installing-Requirements)._

## Getting started

### Universal steps

* first clone
  1. (optional) create working directory
  2. clone the repo locally
  3. install yarn packages
  4. copy `secrets.json` into the project root
* after each fetch/pull
  1. update yarn pacakges
* building and running
  1. go to project directory
  2. run `expo start`

### Mac

First clone

> Create a working directory and go to it
> ```
> mkdir ~/sunnus && cd ~/sunnus
> ```
>
> Clone the repository
> ```
> git clone git@github.com:sunnustech/app.git
> ```
>
> Go into the newly created directory and install all necessary dependencies
> ```
> cd ~/sunnus/app && yarn
> ```
>
> Copy the `secrets.json` file into the root directory of the project.
> (Same location as `example.secrets.json`)
> ```
> cp /path/to/secrets.json ~/sunnus/app/secrets.json
> ```

After fetching updates from github
> ```
> cd ~/sunnus/app && yarn
> ```

To run the app on a local server, run this command from anywhere under
the `app` directory

```
expo start
```

### Windows

Check that npm/yarn and expo are installed with path variables set.

- If needed, download emulators to run on such as [Expo Go][expo-go].
- To init and run, type `expo start` in your terminal to run.

[app-repo]: https://github.com/sunnustech/app
[expo-go]: https://apps.apple.com/app/expo-go/id982107779
[git]: https://git-scm.com/downloads
[insta]: https://www.instagram.com/sunnus_official
[node]: https://nodejs.org
[website]: https://sunnus-dev.vercel.app
[yarn]: https://classic.yarnpkg.com/docs/install
[github]: https://github.com/
[expo]: https://expo.dev/
