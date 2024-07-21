The project is set up right now to use linting and autoformatting.  It's set up with an eye towards Visual Studio Code; if someone wants to get these running in other editors, we may need to really take a look at how things are set up under the hood to figure things out.

In VS code, the current tooling used here is:
- [Prettier  - Code Formatter](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)
  - We have a .prettierrc.json checked in with some options tweaked to handle our Handlebars setup
- [Prettier ESLint](https://marketplace.visualstudio.com/items?itemName=rvest.vs-code-prettier-eslint)
- [Handlebars](https://marketplace.visualstudio.com/items?itemName=andrejunges.Handlebars)

Other plugins that may be helpful:
- [HTML CSS Support](https://marketplace.visualstudio.com/items?itemName=ecmel.vscode-html-css)
- [json](https://marketplace.visualstudio.com/items?itemName=ZainChen.json)
- [.ejs](https://marketplace.visualstudio.com/items?itemName=QassimFarid.ejs-language-support) - honestly not sure if this one comes into play or if I (Scott) just have it installed 
- [Auto Close Tag](https://marketplace.visualstudio.com/items?itemName=formulahendry.auto-close-tag)
- [GitLens](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens) - this add-on is amazing