<p align="center">  
  <img src="https://img.shields.io/badge/aminbiography%20%7C%20Repository-12-skyblue?style=for-the-badge&labelColor=green" alt="aminbiography | Repository No. 12">
   <img src="https://img.shields.io/static/v1?label=Development&amp;message=Study%20Based&amp;color=purple&amp;style=for-the-badge&amp;labelColor=green" alt="Development - Study Based">
</p>

---

# JavaScript Image Carousel     

A simple image carousel project built with HTML, CSS, and vanilla JavaScript. This project demonstrates how to create an automatic image slideshow by dynamically changing image sources using JavaScript.

## Live Demo

[View JavaScript Image Carousel](https://aminbiography.github.io/carousel/)

## Introduction

This repository contains a beginner-friendly image carousel implementation featuring a rotating collection of images.

The carousel uses JavaScript's `setInterval()` method to automatically display images at regular intervals. It updates the image element's `src` attribute to show the next image and loops back to the first image after reaching the end of the collection.

## Features

- Automatic image slideshow.
- Three rotating images.
- Image transition every 1 second.
- Automatic looping from the last image to the first.
- Dynamic image source updates using JavaScript.
- Simple HTML and CSS layout.

## Technologies Used

- HTML5
- CSS3
- JavaScript
- DOM Manipulation
- JavaScript `setInterval()`

## Project Structure

```text
carousel/
├── images/
│   ├── 1.jpg
│   ├── 2.jpg
│   └── 3.jpg
├── carousel.js
├── index.html
└── README.md
```

## How It Works

### HTML

The HTML file provides the carousel structure and an image element that displays the current image.

### CSS

CSS styles the carousel container, centers the content, and controls the image dimensions.

### JavaScript

The JavaScript file:

1. Stores image paths in an array.
2. Tracks the current image index.
3. Uses `setInterval()` to execute an update every 1,000 milliseconds.
4. Updates the image element's `src` attribute.
5. Resets the index to zero when all images have been displayed.

## How to Run Locally

1. Clone the repository:

   ```bash
   git clone https://github.com/aminbiography/carousel.git
   ```

2. Navigate to the project directory:

   ```bash
   cd carousel
   ```

3. Open `index.html` in your web browser.

No additional dependencies or build tools are required.

## Learning Objectives

- Understand basic HTML document structure.
- Apply CSS to style image containers.
- Select and manipulate DOM elements.
- Work with JavaScript arrays.
- Use `setInterval()` for repeated execution.
- Dynamically update HTML attributes.
- Implement basic slideshow logic.

## Purpose

This project is maintained as a practical JavaScript learning exercise to understand DOM manipulation, timed execution, and automatic image rotation.

## Author

**Mohammad Aminul Islam**

---

#JavaScript #ImageCarousel #Carousel #HTML5 #CSS3 #VanillaJavaScript #DOMManipulation #JavaScriptProjects #ImageSlider #WebDevelopment #FrontendDevelopment #JavaScriptLearning #CodingPractice

