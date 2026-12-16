class: center, middle

# Two Cents Project

Where music, news and coding get together

.footnote[A project by Baldo Lazzara]

---

class: cover

---

class: center

# The Idea

.left-column[

## What is 2Cents?

![The 2Cents homepage](images/home-2cents.jpg)

**2Cents** is a fictional music magazine I built for my Web Communication course. Think **Pitchfork** on a slightly smaller budget.

]

.right-column[

## Why music?

I love reading a review and thinking, *“Did we listen to the same album?”* That’s usually when I feel like giving **my two cents**.

But what if you’ve never heard the record? Could the cover and a few lines of a review make you curious enough to **press play**?

It was also a good way to learn web design. I had to fit the covers on a phone screen, turn each one into a link and let you hear a song while reading the review.

]

---

class: center

# How is the site organised?

.left-column[

## The main menu

![The Reviews menu open on the homepage](images/reviews-2cents.jpg)

**Home** features one album from each section. Each preview has a title, a short extract and a cover.

**About Us** lets you in on the joke. A very opinionated AI wrote most of the reviews, and our social links take you straight to Pitchfork.

]

.right-column[

## The four sections

Open **Reviews** and you’ll find four sections with four albums each.

You can browse by year, from Charli XCX’s *BRAT* in **Best of 2024** to Bad Bunny’s *DTMF* in **Best of 2025**.

**Classics** is where you’ll find albums like *London Calling* and *Thriller*.

**Top Ranked** brings together four of my favourite albums, regardless of when they came out.

]

---

class: center

# From the cover to the review

.left-column[

## The preview

<img src="images/anteprima-articolo.jpg" alt="An album preview with its title, opening lines and cover" style="height: 280px; width: auto; margin: auto;">

Some readers recognise the cover first. Others look for the artist’s name. I made both the **title** and the **cover** link to the same review.

]

.right-column[

## Inside the article

I reused the cover in the header so you can recognise the album as soon as the page opens.

![The same cover fills the header of the review](images/articolo-testata.jpg)

A photo and caption break up the text. The **Spotify player** sits just below the last paragraph.

]

---

class: cover1

---

class: center

# The Code

.left-column[

## Behind the scenes

![How HTML, CSS and JavaScript work together](images/Diagram.png)

The site has **22 HTML pages** in all. There’s the homepage, About Us, four section pages and sixteen reviews.

]

.right-column[

## How it fits together

The six main pages sit in the project folder. Each section links to four **HTML** files in its own folder. For example, `top.html` links to the reviews in `TOP/`.

Every page starts with a large image and a menu. The main content comes next, followed by a footer with social links.

One **CSS** file, `style.css`, sets the fonts, colours and menu positions.

The same **JavaScript** file, `script.js`, adds the news headlines to every page.

]

---

class: center

# What is Bootstrap doing?

.left-column[

## On a computer

<img src="images/desktop-2024.jpg" alt="BRAT and Songs of a Lost World side by side" style="height: 260px; width: auto; margin: auto;">

Each Bootstrap `row` has **12 columns**. At **768 px** and above, `col-md-6` gives each preview six columns, so the two albums fit side by side.

]

.right-column[

## On a phone

<img src="images/mobile-2024.jpg" alt="The Cure review below the green BRAT cover" style="height: 260px; width: auto; margin: auto;">

Below **768 px**, each preview fills a whole row. The Cure now appears below Charli XCX without any changes to the HTML.

]

---

class: center

# The two menus

.left-column[

## How do they open?

I used the same two HTML tags for the **Reviews** menu and the little radio.

.left[

```html
<details>
  <summary>Reviews</summary>
  <a href="2024.html">Best of 2024</a>
</details>
```

]

Clicking `summary` opens or closes `details`. The browser handles this, so I didn’t need to write any JavaScript for the menus.

]

.right-column[

## Why a radio?

<img src="images/radio-2cents.jpg" alt="Quick links above the radio icon" style="height: 230px; width: auto; margin: auto;">

A radio felt right for a music site. I used **Bootstrap Icons** for the symbol and `position: fixed` to keep the shortcuts in the bottom right corner.

]

---

class: center

# How do the headlines move?

<video autoplay loop muted playsinline poster="images/notizie-2cents.jpg" style="width: 95%;" aria-label="The headlines scrolling across the 2Cents homepage">
  <source src="images/notizie-2cents.webm" type="video/webm">
  <source src="images/notizie-2cents.mp4" type="video/mp4">
</video>

.left-column[

## JavaScript adds text

I keep **15 headlines** in a list called `notizie`.

`join()` puts a dot between them. I use `textContent` to put the result in the news bar.

]

.right-column[

## CSS moves it

On the site, a CSS animation moves the headlines to the left. Hover over the bar and they pause.

On screens **576 px** wide or smaller, I hide the headlines to leave room for the menu.

]

---

class: center

# Behind the news ticker

.left-column[

## One list for 22 pages

.left[

```html
<span id="notizie"></span>
```

]

Each page starts with an empty `span`.

.left[

```javascript
const barra = document.getElementById("notizie");
barra.textContent = notizie.join("   •   ");
```

]

I edit the headlines in **one file**, `script.js`. When a page loads, the script finds the `span` by its ID and fills it with the updated list.

]

.right-column[

## A 160-second loop

.left[

```css
#notizie {
  animation: scorrimento 160s linear infinite;
}

@keyframes scorrimento {
  from { transform: translateX(0); }
  to { transform: translateX(-100%); }
}
```

]

`-100%` moves the line of text left by its own width. If I add a headline, the text has further to travel in the same 160 seconds, so it scrolls **faster**.

]

---

class: center

# Conclusions

.left-column[

## What I learned

I knew my way around 2Cents. I’d built it, after all. The challenge was learning to **think like a user** visiting the site for the first time.

If I saw the cover of *London Calling*, I’d tap it. I’d be a bit annoyed if nothing happened. So I made both the cover and the title open the review.

Testing the site on different screens taught me to balance **style and usability**. Even a small change in spacing could make a paragraph easier to read or a link easier to tap.

]

.right-column[

## Reflections & Details

Building 2Cents gave me more confidence in using **HTML, CSS and JavaScript** together. With **Bootstrap**, I could try out different layouts without starting from scratch.

What I like about **programming** is that it makes me think through an idea one step at a time. Sometimes I only realise what I’ve overlooked when the code does exactly what I asked it to do.

The most satisfying part was turning a simple idea into a music magazine I’d enjoy browsing myself.

]

---

class: center, middle

# Thank you

.footnote[A project by Baldo Lazzara]
