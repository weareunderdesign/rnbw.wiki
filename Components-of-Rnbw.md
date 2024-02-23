Here we will discuss about the components in rnbw. Here you will get to know different parts of rnbw that combine to make it a visual code editor.

But before jumping onto that let's discuss about the tech stack we chose for rnbw.
Here are the core packages and libraries that we have used to develop rnbw.

* React JS- (frontend library for faster development)
* Typescript - (for detecting type errors during development)
* Redux - (for global state management)
* parse5 - (for parsing the html string and creating a html tree out of it)
* react-complex-tree - (for creating tree like fileview, nodeview, etc)


The entry point of rnbw execution is the file `index.tsx` in the root directory. Here we just simply wrap our main component (which I believe is the actual entry point we need to focus on) `App.tsx` with `redux` store provider.

Let's discover what happens once our app is loaded.

- We make our app ready for nohost(running rnbw without any server by using service workers to have offline functionality), basically making it a PWA.
- Once our app is `nohost` ready we render our project inside a router to determine how the `route or url` handling will happen in our project. Ultimately we will display another components which is `MainPage.tsx`.

That's all that happens in our App.tsx