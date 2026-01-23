# Short Response Questions

Answer the following questions in 2-4 sentences each. Be specific and use vocabulary from the lessons.

## Question 1: Flexbox Basics

What is the difference between a **flex container** and a **flex item**? How do you make an element a flex container?

**Your Answer:** A flex container is the parent element that controls the layout using **Flexbox**, and the **flex items** are the elements inside of it. The container decides how the items are aligned and spaced. You make an element a flex container by adding **display: flex** to it.

## Question 2: Main Axis vs Cross Axis

In Flexbox, what is the **main axis** and what is the **cross axis**? How do `justify-content` and `align-items` work with these axes?

**Your Answer:** The main axis is the direction flex items are laid out in, which is usually horizontal by default. The cross axis runs perpendicular to the main axis. `justify-content` controls alignment along the main axis, while `align-items` controls alignment along the cross axis.

## Question 3: Flexbox vs Grid

When would you use **Flexbox** vs **CSS Grid**? Give an example of a layout that would be better suited for each.

**Your Answer:** **Flexbox** is best used for one dimensional layouts, like arranging items in a row or column, such as a navigation bar. **CSS Grid** works better for two dimensional layouts where both rows and columns matter, like a full page layout or gallery. Each tool is better depending on how complex the layout is.

## Question 4: The `fr` Unit

What does the `fr` unit do in CSS Grid? Explain what `grid-template-columns: 1fr 2fr 1fr` would create.

**Your Answer:** The `fr` unit in *CSS Grid** is used to divide available space into equal parts. Using `grid-template-columns: 1fr 2fr 1fr` creates three columns where the middle column is twice as wide as the other two. This makes the layout flexible without using fixed widths.

## Question 5: Media Queries

What is a **media query** and why are they important for **responsive web design**? Write an example of a media query that applies styles for screens 768px and wider.

**Your Answer:** A **media query** allows you to apply styles based on screen size. They are important for responsive design because they help the layout adjust across different devices. Example:


```css
@media (min-width: 768px) {
  body {
    font-size: 18px;
  }
}
```


## Question 6: Mobile-First Design

What does **mobile-first design** mean? What are the benefits of taking a mobile-first approach versus a desktop-first approach?

**Your Answer:** **Mobile-first design** means starting the design for smaller screens and then adding styles for larger screens. This approach helps keep the design simple and improves performance. It also ensures the site works well on **mobile devices** before scaling up.
