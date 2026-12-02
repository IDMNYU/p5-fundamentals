---
title: Transformers.js
---

The [`ml5` library](../ml5/) and the [Teachable Machine](/../teachable-machine/) projects are the easiest ways to start using AI models in our sketches. They're well documented and maintained, and they provide an easy interface for some of the most common ML tasks.

But, there are other models out there. Lots of them.

Lots of different architectures, different tasks, different libraries....

We can get an idea for the variety of existing open source models by visiting the _models_ section of [Hugging Face](https://huggingface.co/models). Hugging Face is like the GitHub of AI models. It's a platform where companies, researchers, students, anyone can download and upload different AI models.

It's pretty overwhelming and extensive, and not easy to navigate.

One thing that helps is that we can focus on models that run on the browser. A lot of the models on Hugging Face require huge computers and/or huge GPUs to run. Most of them are distributed to be used with libraries written in `Python`, `C` or `Lua`, but there are quite a lot that have been ported to `JavaScript` using a library called [`Transformers.js`](https://huggingface.co/docs/transformers.js/en/index).

## Transformers.js

This is a library written and maintained by the same people who wrote the widely used [transformers](https://huggingface.co/docs/transformers/en/index) library for `Python`. It allows us to download and run models hosted on Hugging Face with an extremely small amount of code.

We can search for `Transformers.js` libraries by clicking on the _lLibraries_ tab and selecting the yellow JS icon (or, follow [this link](https://huggingface.co/models?library=transformers.js&sort=downloads)).

There are over $$5000$$ models available !

Let's start by experimenting with an image description model, found [here](https://huggingface.co/Xenova/vit-gpt2-image-captioning).

The documentation for some of these models is really sparse, but what we have to do is load the molde, then run a `pipeline` object in our sketch to process the images. Something like this:

```js
    let result = await pipeline(mFrame.canvas.toDataURL("image/jpeg"));
```

Easy enough. Let's see how to set this up.

## Setup

The first thing we have to do is load the `Transformers.js` library and get access to its `pipeline` object constructor.

Due to choices made by the developers of the `Transformers.js` library, we can't just load it from a `.js` file in our `index.html`, but instead have to dynamically load it in our sketch. We can do this with:

```js
const module = await import("https://cdn.jsdelivr.net/npm/@xenova/transformers");
```

Now the `pipeline` object constructor will be available as `module.pipeline`. 

We just have to instantiate the model with:

```js
    pipeline = await module.pipeline(
        "image-to-text",
        "Xenova/vit-gpt2-image-captioning",
        { dtype: "q8" }      // quantized: smaller download, slightly less precise
    );
```

We have our model setup, we just have to start using it.

_NB: the word model is reserved in p5.js version 2.x, so don't use it as a variable name!_

## Grabbing Images

Let's make our sketch describe what it sees through the webcam.

Even though these `Transformers.js` models are meant to run on the browser with `JavaScript`, they aren't always as optimized as the `ml5` models, so we don't want to run our image description model on every frame of our video stream.

Let's create a button that captures one frame from the video stream as an image, and we'll use that on our model. This way we can control which images get described by the model.

We'll add a video stream to our sketch with:
```js
mCamera = createCapture(VIDEO, { flipped: true }, setupButton);
```

This should look familiar. This time we're using a [callback function](../concurrency/) called `setupButton` to create and place a button that we can use to trigger the image extraction and description process.

When clicked, this button should grab a frame from the video stream, and do a bit of preprocessing to get it ready for the model. The function that is called when the button is clicked is named `describbeFrame`. It grabs the current frame from our camera and turns it into a format that the model understands.
```js
    mFrame = mCamera.get();
    // the model wants a data URL, not a p5 image object
    mFrame.canvas.toDataURL("image/jpeg");
```

## Inference

Ok. We're ready to have our image described.

We just need to call the model on the image, and then wait for the result.
```js
    mFrame = mCamera.get();
    // the model wants a data URL, not a p5 image object
    let result = await pipeline(mFrame.canvas.toDataURL("image/jpeg"));
    console.log(result);
```

This will help us navigate the format of the result returned by the model. If we look at `result`, we'll see that what we really want to grab is the text in `result[0].generated_text`. We'll put that in a variable and display it on top of the captured image:
<div class="youtube-container s16x9">
  <iframe width="800" height="450" src="https://editor.p5js.org/shfitz/sketches/kcAJNYCT3" frameborder="0" allowfullscreen></iframe>
</div>
[open sketch in new window](https://editor.p5js.org/shfitz/sketches/kcAJNYCT3)