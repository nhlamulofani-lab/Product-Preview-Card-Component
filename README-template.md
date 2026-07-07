# Frontend Mentor - Product preview card component solution

This is a solution to the [Product preview card component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/product-preview-card-component-GO7UmttRfa). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 


## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)
- [Acknowledgments](#acknowledgments)






## Overview

### The challenge

Users should be able to:

- View the optimal layout depending on their device's screen size
- See hover and focus states for interactive elements

### Screenshot

![](![Alt text](image.png)./screenshot.jpg)

Add a screenshot of your solution. The easiest way to do this is to use Firefox to view your project, right-click the page and select "Take a Screenshot". You can choose either a full-height screenshot or a cropped one based on how long the page is. If it's very long, it might be best to crop it.

Alternatively, you can use a tool like [FireShot](https://getfireshot.com/) to take the screenshot. FireShot has a free option, so you don't need to purchase it. 

Then crop/optimize/edit your image however you like, add it to your project, and update the file path in the image above.

**Note: Delete this note and the paragraphs above when you add your screenshot. If you prefer not to add a screenshot, feel free to remove this entire section.**

### Links

- Solution URL:https://github.com/nhlamulofani-lab/product-preview

- Live Site URL: https://nhlamulofani-lab.github.io/product-preview/

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- CSS Grid
- Responsive design
- Google Fonts


### What I learned


Through this project, I improved my understanding of semantic HTML and responsive CSS. I learned how to use Flexbox to create a two-column layout that adjusts to different screen sizes. I also gained experience using CSS custom properties to keep my color scheme consistent and Google Fonts to match the required design. Additionally, I learned how to use media queries to make the webpage responsive on both mobile and desktop devices.

One HTML feature I'm proud of is using the `<picture>` element to display different images on mobile and desktop screens.

```html
<picture class="card-image">
  <source
    media="(max-width:768px)"
    srcset="images/image-product-mobile.jpg">

  <img
    src="images/image-product-desktop.jpg"
    alt="Gabrielle Essence Eau De Parfum">
</picture>
```

One CSS feature I'm proud of is using Flexbox to align and center the product information.

```css
.price{
    display: flex;
    align-items: center;
    gap: 18px;
    margin-bottom: 28px;
}
```

### Continued development


For future projects, I plan to improve my responsive web design skills, practice using Flexbox and CSS Grid for more advanced layouts, and continue learning how to write cleaner, more efficient HTML and CSS code.


### Useful resources

-### Useful resources

- [MDN Web Docs](https://developer.mozilla.org/) - This resource helped me understand HTML and CSS concepts, including Flexbox, semantic HTML, and responsive design.
- [Google Fonts](https://fonts.google.com/) - I used this website to import the Montserrat and Fraunces fonts required for the project and learned how to apply custom fonts using CSS.
- [Frontend Mentor](https://www.frontendmentor.io/) - The project brief and design files provided clear requirements and helped me practice building a responsive webpage from a professional design.



## AI Collaboration

During this project, I used ChatGPT as an AI assistant to help me understand HTML and CSS concepts, improve my responsive design, and troubleshoot layout issues

- Tool used ChatGPT
- How I used it: I used ChatGPT to explain HTML and CSS concepts, help structure my code, troubleshoot styling issues, and provide guidance on creating a responsive layout that matched the design requirements. I also used it to help write parts of my project documentation, such as the README file.
- What worked well: ChatGPT was useful for explaining concepts clearly, identifying mistakes in my code, and suggesting improvements to my HTML and CSS. It also helped me understand best practices for responsive web design.
- What didn't work:Some suggestions required adjustments to better match the project requirements and design. I reviewed and tested the generated code to ensure it worked correctly before using it.



## Author

## Author

- Name - Nhlamulo Sibuyi
- -Website - [Nhlamulo Sibuyi](https://nhlamulofani-lab.github.io/product-preview/)
- Frontend Mentor - [@nhlamulofani-lab](https://www.frontendmentor.io/profile/nhlamulofani-lab)



## Acknowledgments

I got helped by Sihle Makhunga he explained the depth of the project to me in a way i could i understand.
