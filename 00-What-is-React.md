### Aside on what is React

I'm just blatantly going to steal this section from a blog post (http://blog.andrewray.me/reactjs-for-stupid-people/)

>How does React compare to Angular, Ember, Backbone, et al? How do you handle data? How do you contact the server? What the heck is JSX? What is a "component"?

> Stop.

>Stop it right now.

> **React is ONLY THE VIEW LAYER.**

>React is often mentioned in the same breath as other Javascript frameworks, but "React vs Angular" doesn't make sense because they aren't directly comparable things. Angular is a complete framework (including a view layer), React is not. This is why React is so confusing to understand, it's emerging in an ecosystem of complete frameworks, but it's just the view.

>React gives you a template language and some function hooks to essentially render HTML. That's all React outputs, HTML. Your bundles of HTML / Javascript, called "components", are allowed things like storing their own internal state in memory (such as which tab is selected in a tab view), but in the end you just barf out HTML.

This isn't going to be explaining what is React, there's at least a hundred places online that do more of that, if you want to read them do. The point of this is to get folks to a point where they can not be confused when front-end folks start talking about actions and reducers and components and state. We'll go over them, you'll write them, and hopefully have a bit better understanding. 

