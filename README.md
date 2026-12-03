# Frontend Mentor - FAQ accordion solution

![Design preview for the FAQ accordion coding challenge](./design/faq-accordion.png)


### The challenge

Users should be able to:

- Hide/Show the answer to a question when the question is clicked
- Navigate the questions and hide/show answers using keyboard navigation alone
- View the optimal layout for the interface depending on their device's screen size
- See hover and focus states for all interactive elements on the page

### Links

- Solution URL: (https://github.com/Sven-27/faq-accordion-main)
- Live Site URL: (https://sven-27.github.io/faq-accordion-main/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- Mobile-first workflow


### What I learned

Below some examples of what i learned:

With html i am proud of the fact that i created a good structure. Like for example using the elements details and summary. Then there is no javascript needed for it to work. 

```html
 <details name="faq" open>
      <summary><span>What is Frontend Mentor, and how will it help me?</span></summary>
      <p>
        Frontend Mentor is a platform that offers realistic coding challenges to help developers improve their frontend coding skills with projects in HTML, CSS, and JavaScript.
        It's suitable for all levels and ideal for portfolio building.
      </p>
    </details>
```

With CSS i am proud that i used clamp() and min() for responsiveness. 

```css
   width: min(600px, 100% - 3rem);
   background-size: clamp(24px, 6vw, 30px);
   font-size: clamp(16px, 3vw, 18px);
```

## Author

- Frontend Mentor - (https://www.frontendmentor.io/profile/Sven-27)

