This template improves the developer experience when using [Visual Studio Code](https://code.visualstudio.com/) and [GitHub](https://github.com).

# What's Included

## [Extensions](../../.vscode/extensions.json) 🔌

This template includes recommended extensions that improve formatting, testing, and troubleshooting in Visual Studio Code.

### [Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode) 💅

- Formats Code with Opinionated Rules

https://user-images.githubusercontent.com/25012869/125014266-5cd3aa80-e03b-11eb-8a5c-80708376b80a.mp4

### [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) 🌐

- Serves the [src](../../src) folder on [http://127.0.0.1:5500](http://127.0.0.1:5500)
- Refreshes Browser on Save

https://user-images.githubusercontent.com/25012869/125108681-5c292b80-e0b0-11eb-98ac-41ce2babc13b.mp4

### [HTMLHint](https://marketplace.visualstudio.com/items?itemName=mkaufman.HTMLHint) 🔎

- Analyzes HTML for Problems

https://user-images.githubusercontent.com/25012869/125381194-79d0ec00-e361-11eb-957d-6e9992478b7a.mp4

## [Workflows](../workflows) 🪄

This template includes a workflow that improves deployment via GitHub Pages.

### [Continuous Delivery](../workflows/cd.yml) 🚚

- Copies the [src](../../src) folder to the [gh-pages](../../../../tree/gh-pages) branch

## Folders 📁

### [src](../../src) 💎

It is common practice to put any source code in a `src` folder. Everything you add to your project that isn't a configuration file should go in the `src` folder.

### [.vscode](../../.vscode) 👩‍💻

This folder stores [settings](../../.vscode/settings.json) and [extension recommendations](../../.vscode/extensions.json) for Visual Studio Code. This template hides the `.vscode` folder in the explorer to prevent accidental modification or deletion. You can unhide it in Visual Studio Code with the `Files: Exclude` setting.

### [.github](../../.github) 🐙

This folder stores GitHub [workflows](../../.github/workflows) and this [README.md](./). This template hides the `.github` folder in the explorer to prevent accidental modification or deletion. You can unhide it in Visual Studio Code with the `Files: Exclude` setting.

## Files 📄

This template includes files and folders that help you get started with a basic web repository.

### [README.md](../../README.md) 👀

The README.md file displays automatically when someone visits your repository page on GitHub.com. It is an opporunity to summarize your project to visitors and/or give instructions on how they can run in locally on their own computer.

### [index.html](../../src/index.html) 🏠

Every static website will need at least one HTML file to function. Given this, an `index.html` file is included in the root of your `src` folder. This also ensures that your `Go Live` button for [Live Server](#Live-Server) works the first time you open your project.
