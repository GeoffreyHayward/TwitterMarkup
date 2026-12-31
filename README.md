# TwitterMarkup

In 2013 I wrote a little JavaScript library to turn Twitter usernames, hashtags and shortened `t.co` URLs into clickable links. I could give it a whole list of tweets in one go.

[Read the retrospective — Turning Tweets into HTML with JavaScript in 2013](https://geoffrey.run/computing/turning-tweets-into-html-with-javascript-in-2013/)

[Try the interactive example](https://geoffrey.run/computing/turning-tweets-into-html-with-javascript-in-2013/examples/demo1) to compare the original code with a version that builds links from text and DOM nodes. Try typing an email address and see which part TwitterMarkup turns into a link.

## How it worked

```html
<ul id="myTweets">
    <li>Ask @example about #Joomla.</li>
</ul>
<script src="TwitterMarkup.js"></script>
<script>
    TwitterMarkup.transform(document.getElementById('myTweets'));
</script>
```

## Running the original demo and tests

Download or clone the repository, then open either file in a browser.

- [demo.html](demo.html) shows three of my original tweets, including the announcement of my Joomla ResponsiveMedia plugin.
- [SpecRunner.html](jasmine-standalone-2.6.2/SpecRunner.html) runs the [four Jasmine tests](jasmine-standalone-2.6.2/spec/TwitterMarkupSpec.js).

## Project status

I’ve archived this project for reference. The [original implementation](TwitterMarkup.js) runs regular expressions over an element’s `innerHTML`. It can mistake part of an email address for a username and rewrite existing links. Some of the links in the original demo may no longer work.
