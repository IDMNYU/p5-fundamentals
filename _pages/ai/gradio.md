---
title: Gradio Models
---

We can't really talk about AI without talking about LLMs and diffusion models.

One step up in complexity from the models [we just used](../transformers/), these generative models usually require more resources to run. It doesn't mean that we can't use them in our sketches, but we have to offload their processing and execution to computers with large amounts of memory, faster processors and usually some GPUs.

We'll do this by making _API_ calls to servers or services that run these bigger models:

<div class="scaled-images left w75">
  <img src="{{ 'assets/images/ai/gradio-server-00.jpg' |relative_url }}">
</div>

Let's take a look at a few examples.

## Hugging Face / Gradio

Besides being the GitHub of open source models, Hugging Face also hosts models that we can interact with through code and APIs. 

We can use a library called [`Gradio`](https://www.gradio.app/) for this purpose. This library was developed to facilitate the creation of simple web interfaces for complex models, but when deployed to Hugging Face, `Gradio` apps also expose API _endpoints_ that allow us to run models remotely.

We can start by looking [here](https://huggingface.co/spaces) for different models that people have set up to run on the Hugging Face servers, and then figure out how to connect and interact with them from our sketches.

In our image description transformer example, not only did running the model on the browser freeze our sketch, the results were also not very accurate because it's an older model.

We'll use the same structure for our new sketch, so we can reuse a good portion of the code from above, but this time let's try the image description model hosted [here](https://huggingface.co/spaces/aifeifei798/Image-To-Flux-Prompt).

The first thing we do is visit the model's [interface page](https://huggingface.co/spaces/aifeifei798/Image-To-Flux-Prompt) and scroll down to the bottom until we see the _Use via API_ button. Clicking on that button and then selecting the `JavaScript` option, we get something like this:

<div class="scaled-images left">
  <img src="{{ 'assets/images/ai/gradio-api-00.jpg' |relative_url }}">
</div>

Again, we can't import the `Gradio` library using the code they have there, but we can load it  using:
```js
let url = "https://cdn.jsdelivr.net/npm/@gradio/client@2.9.0/dist/index.min.js";
const module = await import(url);
```

Then, we can follow the rest of the code for setting up a client:
```js
  client = await module.Client.connect("aifeifei798/Image-To-Flux-Prompt");
```

We are now set to call inference on our image with:
```js
result = await client.predict("/feifeichat", {
  image: exampleImage, 
});
```

But !! the model expects an image `blob` (_binary large object_), not a `p5.js` image, nor an image `dataURL` like before.

In order to turn our camera frame into a `blob` we can call the `blob()` method of our frame, but since this is an operation that can take a while, we have to do this asynchronously.
```js
  let blob = await (await fetch(mFrame.canvas.toDataURL("image/jpeg"))).blob();
```
In out setup, we can declare a method to manipulate the blob for us
```js
handleFile = module.handle_file;
```
and then call the model passing the blob object along:
```js
  let result = await client.predict("/feifeichat", {
    image: handleFile(blob),
  });
```

The actual caption is inside `result.data[0]`. And we can just assign that to the `caption` variable to see it on the canvas:

<div class="youtube-container s16x9">
  <iframe width="800" height="450" src="https://editor.p5js.org/shfitz/sketches/zlSViAwbN" frameborder="0" allowfullscreen></iframe>
</div>
[open sketch in new window](https://editor.p5js.org/shfitz/sketches/zlSViAwbN)


This model takes a bit longer to run, but it's way more accurate and descriptive.