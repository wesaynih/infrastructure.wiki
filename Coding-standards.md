## JSDoc

We use a subset of JSDoc annotations, as defined by Closure Compiler. See this document for the complete syntax: [Annotating JavaScript for the Closure Compiler](https://developers.google.com/closure/compiler/docs/js-for-compiler#tags)

Short takeaways:
* Use `@return` instead of `@returns`.
* Use `string`, `number` and `boolean` instead of `String`, `Number` and `Boolean`.

## Configure Sublime to maintain coding standards

To maintain coding standards, it is good practice to use project guidelines. For following these rules it is helpful to configure Sublime Text and make it detect coding violations, like using too much/too little whitespace for example!

1. Open Sublime and press `Cmd+Shift+P` (OS X)
2. Type _install_ and choose `Package Control: Install Package`
3. Find and select `EditorConfig`
4. Find and select `SublimeLinter`
5. Find and select `SublimeLinter-contrib-eslint`
6. Install `eslint` on your computer with `sudo npm install -g eslint` in Terminal
7. Make sure you have a file names `.eslintrc` in the root of your project
8. Restart Sublime and test if a violation of the code guidelines is detected (an extra space for example)