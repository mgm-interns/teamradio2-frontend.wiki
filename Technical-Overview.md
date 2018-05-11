##  Introduction
Team Radio is an open source application for sharing and listening music in realtime like a live radio.
The frontend is using ReactJS v16, Redux, Bootstrap v4, Webpack v4.

## UI
UI is based on template [CoreUI-React](https://github.com/mrholek/CoreUI-React/tree/master/React_Starter).
![core-ui template](https://camo.githubusercontent.com/5a79024cc11367c4d41200097d85bfd8cf796ccd/68747470733a2f2f67656e6573697375692e636f6d2f696d672f62756e646c65322e706e67)
## Authentication
- OAuth2 (Facebook, Google)
- OAuth ([back-end](https://github.com/mgm-interns/team-radio-services))
## Realtime technology
- SSE (Server-Sent-Event): See in Services/SSE
##  Folder Structure
```
team-radio/
    README.md
    node_modules/
    package.json
    webpack.config.js
    env
        ...
    .env
    public
        img
            …
        index.html
        favicon.ico
    scss
        …
    src
        BaseComponents
        Components
            …Common Components
        Configuration
            DependencyInjection
            Redux
            ServiceWorker
        Containers
            FullLayout
        Models
            User
            Station
            Song
        Helpers
            …
        Services
            Http
                User
                Station
                ...
            Web Socket
                Station
                ...
        Modules
            User
                Components
                    Login
                    Register
                    ...
                Redux
                  Actions
                    ...
                  Constants
                    ...
                  Types
                    ...
                  Reducers
                    ...
            Station
                Components
                    ...
                Redux
                  Actions
                    ...
                  Constants
                    ...
                  Types
                    ...
                  Reducers
                    ...
        Pages
            ForgotPassword
            Help
            Home
            Login
            Profile
            Register
            ResetPassword
            Station
            ...
        index.tsx
        routes.ts
```
For the project to build, these files must exist with exact filenames:
- public/index.html is the page template;
- src/index.tsx is the TypeScript entry point.

You can delete or rename the other files.