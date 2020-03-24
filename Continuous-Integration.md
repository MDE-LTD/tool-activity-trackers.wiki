As a key part of Agile development Continuous Integration (CI) is a core capability for automatically testing code before it is merged (Push request) with the Master branch (Trunk).

## Travis-CI
For public repositories [Travis-CI](https://travis-ci.org/) can be used for free.
For private repositories [Travis CI](https://travis-ci.com) can be used for a paid subscription.

### Initial Setup
Travis CI has instructions for setting up Github available [here](https://docs.travis-ci.com/user/tutorial/).
1. Go to Travis-ci.com and Sign up with GitHub
2. Accept the Authorization of Travis CI, you’ll be redirected to Github
3. Click the green Activate button, and select the repositories you want to use with Travis CI
4. Add a .travis.yml file to your repository root folder containing the config for Travis CI
Travis CI will check the added repositories for .travis.yml files, once found Travis CI will attempt to run any defined tests for the specified configuration.

### Build Status
The build status is added automatically to Github providing the repository is added to the Travis CI configuration.  For any branch or commit a green tick (pass) or red cross (fail) will be shown to the right of the description.

### Build Status - Github Readme Integration
The build status can be linked from Travis CI to the GitHub Readme.md file in Markdown format by following these steps
1. Go to https://travis-ci.org/{username or org}/{repository}
2. Click the Status Image (a pop-up will appear)
3. Select a branch, then click the dropdown Image URL ▼ and set it to Markdown ▼
4. Copy Paste the code (starts with [![Build Status]) to your README.md file
    - It is suggested to add this to the very top and bottom of your README.md file
5. Git add, commit & push. Refresh github and you'll see the image now.