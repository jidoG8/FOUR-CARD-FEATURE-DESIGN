# Frontend Mentor - Four card feature section solution

This is a solution to the [Four card feature section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/four-card-feature-section-weK1eFYK). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Frontend Mentor - Four card feature section solution](#frontend-mentor---four-card-feature-section-solution)
  - [Table of contents](#table-of-contents)
  - [Overview](#overview)
    - [The challenge](#the-challenge)
    - [Screenshot](#screenshot)
    - [Links](#links)
  - [My process](#my-process)
    - [Built with](#built-with)
    - [What I learned](#what-i-learned)
    - [Continued development](#continued-development)
    - [Useful resources](#useful-resources)
  - [Author](#author)

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the site depending on their device's screen size

### Screenshot

![DESKTOP-VIEW](image-4.png)
![MOBILE-VIEW](image-5.png)

### Links

- Solution URL: [View the source code.](https://github.com/jidoG8/FOUR-CARD-FEATURE-DESIGN.git)
- Live Site URL: [Checkout the live preview.](https://jidog8.github.io/FOUR-CARD-FEATURE-DESIGN/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- CSS Grid
- Mobile-first workflow

### What I learned

- I learned about how to span columns and rows in grid layout.
- I also learned how to use grid layout and flex layout together in when designing different layouts within webpage.

**Here are some lines of codes i'm proud of 🤗😁**

```html
<!-- Card-1 -->
<article class="card card__left">
	<section class="card__accent accent__cyan"></section>
	<section class="card__content">
		<h2 class="card__title">Supervisor</h2>
		<p class="card__text">Monitors activity to identify project roadblocks</p>
		<section class="card__icon supervisor">
			<img src="./img/icon-supervisor.svg" alt="" />
		</section>
	</section>
</article>
```

```css
/* ALIGNING ELEMENTS  USING GRID  */
.card__left {
	grid-column: 1;
	grid-row: 1 / 3;
	align-self: center;
}

.card__right {
	grid-column: 3;
	grid-row: 1 / 3;
	align-self: center;
}

.card__top {
	grid-column: 2;
	grid-row: 1;
	transform: translateY(-22px);
}

.card__bottom {
	grid-column: 2;
	grid-row: 2;
	transform: translateY(12px);
	z-index: 2;
}
```

### Continued development

I there's still more for me to learn about grid and flex layout, to really cemment my knowledge on these concepts, i look forward to creating more layouts using both grid layouts and flex-boxes till confident.

### Useful resources

- [WebBoss](https://courses.wesbos.com/account) - This resources has helped me gain a deeper insights into grid and flex layouts.
- [CSS IN DEPTH](https://www.amazon.com/CSS-Depth-Second-Keith-Grant-dp-1633437558/dp/1633437558/ref=dp_ob_image_bk/) - This book contained some useful and indepth information on both grid layout and flex layout and it has contributed towards me understanding these concepts.

## Author

- Frontend Mentor - [@jidoG8](https://www.frontendmentor.io/profile/jidoG8)
- Twitter - [@OjjaC1253](https://x.com/OjjaC1253)
- LinkedIn - [@ojja-caesar](https://www.linkedin.com/in/ojja-caesar-134980345/)
