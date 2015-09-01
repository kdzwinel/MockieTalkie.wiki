## Structure
Extension consist of three apps:
- background and content scripts (with bunch of libraries) - vanilla JS - responsible for mocking and recording XHR requests
- action button popup - vanilla JS + bootstrap - takes commands from the user (start mocking/recording or stop)
- options page - angular 1.x + bootstrap - mock management (CRUD), help and about page. This app requires to be built (see the next section).

## Installation

- clone the repo
- go to the options_page folder
- `npm install`
- `grunt build:dev`
- open Chrome extensions page (`chrome://extensions/`)
- enable "developer mode"
- click "Load unpacked extension.." button
- point to the main extension's folder ("MockieTalkie", one with `mainfest.json`)
