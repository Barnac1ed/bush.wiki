# Preface
> **Note:** If you want to suggest a game or feature instead of adding it yourself, visit the [issues page](https://github.com/Barnac1ed/bush/issues).
<hr>

**Required skills to getting a game and downloading it:**
- `Intermidiate - Advanceded` knowledge of HTML, CSS, and JavaScript
- `Intermidiate - Advanceded` knowledge of networking
- `Advanced` problem solving skills
- `Basic` knowledge of CLI
- `Basic` knowledge of NodeJS

**Required skills to creating a feature:**
- `Intermidiate - Advanceded` knowledge of HTML, CSS, and JavaScript
- `Intermidiate - Advanceded` knowledge of NodeJS
- `Basic` problem solving skills

> If you already have a game downloaded, read the [adding a game](https://github.com/Barnac1ed/bush/wiki/Contributing#configuring-a-game) section.

> If you already have a feature ready to be added, read the [adding a feature](https://github.com/Barnac1ed/bush/wiki/Contributing#adding-a-feature) section.

<hr>

# Contributing New Games
## Downloading a game
1. Find a game
    - Has to be a **WebGL** or **HTML5** game
2. Install [NodeJS](https://nodejs.org/)
3. Run `npm run har-download`
4. `🚧 WIP 🚧`

<hr>

## Configuring a game
### Info.js
Once you have a game downloaded, here are the next steps.

First, create a `info.js` file in the main directory. Paste in the following code as its content:
```js
const path = "./games/";
module.exports = {
  name: "",
  banner: path + "/banner.png",
  authors: "",
  path: path,
};
```
Inside of the value of the `path` variable, add the name of your game, **replacing spaces with dashes** and other characters that can't be be used, such as quotation marks.

Inside of `module.exports`, set the `name` property to the name of your game. Also, set the `author` property to the authors of your game.

<hr>

### Banner.png
Now that you have configured info.js, you can create a `banner.png` file. Use a tool like [Pixlr](https://pixlr.com/e/) to create a banner using the logo of your game, or just cropping one from the web. **Make sure it is 427x339**

<hr>

## Importing the game
**Additional Prerequisites:** Git

Now that your game is ready, let's import it to **Bush**.

1. Go to [Bush's Main Page](https://github.com/Barnac1ed/bush)
2. Press the `fork` button.
3. Run the command `git clone https://github.com/<username>/bush` in your command prompt, replacing `<username>` with your GitHub username.
4. Set our Git config to your GitHub account.
5. Run `explorer .` if you're on Windows, `thunar .` or something else if you are running Linux, etc.
6. Paste your game into the src/games folder of **Bush**.
7. Run `node .` in command prompt and click on the link to see the game.
8. Run `git push` in command prompt.
9. Open the [pulls](https://github.com/Barnac1ed/bush/pulls) and open a new pull request and detail the game you added.
10. Wait for it to be merged, **NOTE:** `this make take multiple days to be accepted.`

<hr>

# Contributing New Features
`🚧 WIP 🚧`