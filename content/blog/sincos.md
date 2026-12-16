---
title: Visualizing Sine and Cosine
description: Using Python's manim library
date: 2026-12-15
tags: tech
draft: false
---



<hr />

One of the most important concepts in trigonometry is how do functions like **sine** and **cosine** behave in the **Unit Circle**. 

Basically, if you have a circle or Radius = 1, and you have a point moving around the circle, sine is defined as the vertical distance between that point and the X axis, while cosine is defined as the horizontal distance between that point and the Y axis (if the horizontal distance lies to the left of the Y axis, or the vertical distance lies below the X axis, they are considered negative). 

<p><img src="/img/sincos.png" /></p>

The angle vs. the X axis formed by the ray going from the origin to the point in question is the angle of rotation θ, which is usually given in **radians**, and it is measured in the counterclockwise direction.

By looking at the Unit circle graph, we conclude that the value of the sine of the angle of rotation θ is **0** when the angle is **0**, **π** or **2π**, and every **π** radians thereafter. The maximum sine value will be **1**, at **π/2**, and the minimum will be **-1** at **3π/2**.

The cosine, on the contrary will have its maximum value of **1** at angles **0** and **2π**, and a minimum of **-1** at **π**. The cosine will have a value of **0** at both **π/2** and **3π/2**, and every **π** radians thereafter.

The following animation was created using `manim`, a Python package to create interactive math graphics. You can easily visualize how sine and cosine behave as the angle in the unit circle changes.

The first animation shows the behavior of the sine function, the second one the cosine, and the third one both the sine and the cosine at the same time.

<br />

## Sine
<p>
<video controls>
  <source src="/img/SineCurveUnitCircle.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>
</p>

<br />

## Cosine
<p>
<video controls>
  <source src="/img/CosineCurveUnitCircle.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>
</p>

<br />

## Sine and Cosine
<p>
<video controls>
  <source src="/img/SineCosineCurveUnitCircle.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>
</p>