### Looping (002)

So, now that we understand that we've built the world's most complicated static page. We're going to demonstrate how you can use javascript to loop over an array of things and render some element based on them. 

You've probably noticed that we're actually just returning what looks like some HTML? Well, that's a bit of a trick. What we're actually returning are a bunch of function calls that eventually return what we need to render the DOM. This is a really complicated way of saying that we can just use plain javascript in our templates because our templates are actually just javascript. Confused? That's fine, the important thing to remember here is that if you want to loop over some array and output based on it, you can. The only trick is that, in javascript, functions can only return ONE thing. The easy way to remember this is each component must have a root node. I tend to wrap a lot of things in \<div\> tags. 

For example, to render 6 elements counting up:

```
import React, { Component } from 'react';

export default class App extends Component {
  render() {
		const myArray = [0, 1, 2, 3, 4, 5, 6]; 
    return (
      <div>
        {myArray.map((el) => <div>{el}</div>)}
      </div>
    );
  }
}
```

You've probably noticed, it's a function that maps each element to some DOM structure. You can think of simple components as that.


Now, for those of you following along at home, open your javascript console, you should see some gnarly looking error that claims it's a warning. 

>Warning: Each child in an array or iterator should have a unique "key" prop. Check the render method of `App`. See https://fb.me/react-warning-keys for more information.

You could click on that link and it would explain that if you have an array of things you need to provide a unique "key" prop... Ember take note, error messages are read by human beings who occasionally like to do things that aren't dig through your source code. 

Ok, so, if you read that link, congrats, if not, all we need to do is add a property onto the div in the array we are returning named "key" with some unique value. Oh, hey, our values in the array are all unique? Cool. If they weren't you can accept a second argument into your callback function in the map that will give you an index. 

Ok, your loop should look like: 

```
  {myArray.map((el, i) => <div key={i}>{el}</div>)}
```

And the whining red error message is gone now. 

What you should be taking away from this:

- Handlebars was annoying, this is less bad
- It's just javascript
- If you need to use raw javascript inside your return you can do it by wrapping whatever you're writing inside `{}`
- React Errors are at least mildly useful even if they couldn't write out the word properties. 