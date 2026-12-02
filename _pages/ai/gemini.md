---
title: Gemini API
---

Ok. Let's look at even bigger models!

Hugging Face and `Gradio` apps are really good ways to experiment with open source models, but sometimes we might want to look at some of the commercial models, like `chatGPT` or `Gemini`.

The process/code is similar to how we used models through `Gradio` because we'll need to make API requests to servers:

<div class="scaled-images left w75">
  <img src="{{ 'assets/images/ai/gemini-server-00.jpg' |relative_url }}">
</div>

## Gemini

Let's take a look at how to use Google's `Gemini` models to describe images.

We can start with the  `Transformers.js` [image description sketch](https://editor.p5js.org/shfitz/sketches/kcAJNYCT3) we used previously and add a text input field for pasting a Gemini "_API key_".

_API keys_ are how companies keep track of who is using their APIs and services. In this case, it's how Google keeps track of how often we use Gemini and if we're not going over any of the limits of their free tier.

In order to get an _API key_ we have to be logged into a Google account and start an AI Studio project [here](https://aistudio.google.com/). Clicking on the _Get API key_ button and then the _+ Create API key_ button should be enough to start a project and get a key.

<div class="scaled-images left">
  <img src="{{ 'assets/images/ai/gemini-api-00.gif' |relative_url }}">
</div>

We have to save this key somewhere safe. It's like a password for logging into the Gemini servers.

Now, we can head over to the Gemini API documentation [here](https://ai.google.dev/gemini-api/docs/text-generation#javascript), and see how to add a Gemini client to our `p5.js` sketch.

<div class="scaled-images left">
  <img src="{{ 'assets/images/ai/gemini-api-00.png' |relative_url }}">
</div>

Again, we'll have to adapt this to work in a `p5.js` sketch. It's not that bad.

Because we need an API key when creating a `GoogleGenAI` object, we'll just put most of our model code inside the `describeFrame()` function. Even the code that sets up the model.

This way, when we hit the _Describe_ button for the first time, our `gemini` variable will be un-instantiated, and we'll load the library, read the API key value from the text box, and create a `GoogleGenAI` object:
```js
  let geminiKey =apiText.value();

  if (!gemini) {
    const module = await import(url);
    gemini = new module.GoogleGenAI(
      { apiKey: geminiKey });
  }
```

If we dig around the API documentation enough, eventually we'll find [this bit of code](https://ai.google.dev/gemini-api/docs/image-understanding#javascript_1) that describes how to send images to the model, we have to adapt this to `p5.js`.

The first thing we have to do is make sure our image's `dataURL` is in `jpeg` format, and remove the header that specifies that it's in `jpeg` format:
```js
mFrame.canvas.toDataURL("image/jpeg").replace("data:image/jpeg;base64,", "")
```

Then we can create an image data object:
```js
  let imgData = {
    data: mFrame.canvas.toDataURL("image/jpeg").replace("data:image/jpeg;base64,", ""),
    mimeType: "image/jpeg",
  };
```

And, finally, call the model with the image data and a prompt asking it to describe the image:
```js
  let response = await gemini.models.generateContent({
    model: "gemini-3.5-flash-lite",
    contents: [
      { text: "describe this image in a few sentences" },
      { inlineData: imgData },
    ],
  });
```

The description will be in `response.text`.

```js
caption = response.text;
```

There is the opportunity to pass some text that can configure the model when it is sent to the server. You can change the default "describe this image in a few sentences" by updating the `text` value with a varialble:

```js
voicestyle = styleInput.value();

  let response = await gemini.models.generateContent({
    model: "gemini-3.5-flash-lite",
    contents: [
      { text: voicestyle },
      { inlineData: imgData },
    ],
  });
  caption = response.text;
```

Now we can run this sketch and get some descriptions from Gemini. We just have to make sure we have our API key in the text box:

<div class="youtube-container s16x9">
  <iframe width="800" height="450" src="https://editor.p5js.org/shfitz/sketches/rPkiDYQcB" frameborder="0" allowfullscreen></iframe>
</div>
[open sketch in new window](https://editor.p5js.org/shfitz/sketches/rPkiDYQcB)

## Chatting with Gemini

Chatting with the model is even easier, in terms of the code. It can be exactly the same as above, but we don't need to encode an image:
```js
let response = await gemini.models.generateContent({
  model: "gemini-3.5-flash-lite",
  contents: [
    { text: "Why is the sky blue?" }
  ],
});
```

Here's a sketch with a text box for inputting questions to the model:

<div class="youtube-container s16x9">
  <iframe width="800" height="450" src="https://editor.p5js.org/shfitz/sketches/HObo1er8d" frameborder="0" allowfullscreen></iframe>
</div>
[open sketch in new window](https://editor.p5js.org/shfitz/sketches/HObo1er8d)




