# Frontend Mentor - QR code component solution

This is a solution to the [QR code component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/qr-code-component-iux_sIO_H). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Frontend Mentor - QR code component solution](#frontend-mentor---qr-code-component-solution)
  - [Table of contents](#table-of-contents)
    - [Screenshot](#screenshot)
    - [Links](#links)
  - [My process](#my-process)
    - [Built with](#built-with)
    - [What I learned](#what-i-learned)
    - [Continued development](#continued-development)


### Screenshot

![](./Screenshot.png)


### Links

- Solution URL: [Add solution URL here](https://github.com/IvanScquizzato/QR-CODE-COMPONENT-SOLUTION)
- Live Site URL: [Add live site URL here]( https://ivanscquizzato.github.io/QR-CODE-COMPONENT-SOLUTION/)

## My process
I started with the card in the html. I chose a figure with an img inside for the QR, an h2 for the highlighted text and a paragraph for the last one. I am not sure of this desition because of the abscence of the h1 and the figcaption. The reason I sticked with that is because the highlighted text didn´t seem to represent the main content of the page nor a description of the image. 
Then, I made the body a flex display to center the card. The card is also a flex display to center the items in a column.
The image is a block element that ocupies 100% of the width of the card´s content that adapts the height automaticaly, so I can focus only on the size of the card.
I put the font size as the top and bottom margin for the h2 and a 5% left and right margin for both texts.
In the design, there is an empty space below the card, so I added an extra padding to the bottom to imitate that.
The design is mobile first, so the width of the card starts at 85% of the page. When it passes the 375px threshold, it´s set to 300px. After the 1440px breakpoint, it´s set to 400px and the font size increases. For landscape mode in mobile, the width is set to 200px and the font size decreases. I´m am not really sure if this is the correct way to adapt to diferent sizes.


### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox


### What I learned

This was my first project after watching a tutorial, so I had my first experience building a website.


### Continued development

I´d like to learn the correct way to resize the page depending on the resolution. My implementation here felt arbitrary.

