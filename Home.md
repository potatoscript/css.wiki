# 🎨 **CSS3 Tutorial** 🎨

CSS (Cascading Style Sheets) is a language that helps us style the web! You can change how things look, like changing colors, making text bigger, or even adding animations.

---

### ✨ **Table of Contents** ✨
1. [What is CSS?](#What-is-CSS)
2. [How to Use CSS](#How-to-Use-CSS)
3. [Animate](#Animate)
4. [Button Styles](#Button-Styles)
5. [Flip Card](#Flip-Card)
6. [Shadow Effects](#Shadow-Effects)
7. [Tables](#Tables)
8. [Pseudo-classes](#Pseudo-classes)
9. [Select and Option Styling](#Select-Option-Styling)
10. [Legend & Fieldset](#Legend-Fieldset)
11. [Colors and Gradients](#Colors-and-Gradients)
12. [Text Effects](#Text-Effects)
13. [Responsive Design](#Responsive-Design)
14. [Icons in CSS](#Icons-in-CSS)
15. [Animations](#Animations)

---

### 📖 **What is CSS?** 📖
CSS is a way to make your website beautiful! Just like you choose clothes to wear and style your hair, CSS helps you style the parts of your website.

#### Example:
```css
p {
  color: red;
}
```
This makes the text in `<p>` red!

---

### 🖌️ **How to Use CSS** 🖌️
You can use CSS in three ways:
1. **Inline**: Write it inside HTML tags.
2. **Internal**: Write it inside a `<style>` tag in the HTML `<head>`.
3. **External**: Write it in a separate `.css` file and link it in your HTML.

#### Example:
```html
<head>
  <link rel="stylesheet" href="styles.css">
</head>
```

---

### 💫 **Animate** 💫
CSS lets you make cool animations! Watch how this box changes color.

```css
@keyframes colorChange {
  from { background-color: red; }
  to { background-color: yellow; }
}

.box {
  width: 100px;
  height: 100px;
  background-color: red;
  animation: colorChange 3s infinite;
}
```
**Explanation**: The box changes from red to yellow forever!

---

### 🟢 **Button Styles** 🟢
You can style buttons to make them look more fun! 🎉

```css
button {
  background-color: lightblue;
  padding: 10px;
  border-radius: 5px;
  font-size: 16px;
}
```
This will create a button that’s blue and has rounded corners!

---

### 🃏 **Flip Card** 🃏
Here’s a fun card that flips when you hover over it! 🃏

```css
.flip3D {
  width: 250px;
  height: 250px;
  margin: 10px;
  float: left;
}

.flip3D > .front {
  position: absolute;
  text-align: center;
  transform: perspective(650px) rotateY(0deg);
  background: #d6e7e2;
  width: 250px;
  height: 250px;
  border-radius: 30px;
  backface-visibility: hidden;
  transition: transform 0.5s linear;
}

.flip3D > .back {
  position: absolute;
  text-align: center;
  transform: perspective(650px) rotateY(180deg);
  background: #daeac8;
  width: 250px;
  height: 250px;
  border-radius: 30px;
  backface-visibility: hidden;
  transition: transform 0.5s linear;
}

.flip3D:hover > .front {
  transform: perspective(600px) rotateY(-180deg);
}

.flip3D:hover > .back {
  transform: perspective(600px) rotateY(0deg);
}
```
When you hover over the card, it flips!

---

### 🌀 **Shadow Effects** 🌀
Adding a shadow can make your website look cooler!

```css
.shadow {
  border: 2px groove threedface;
  box-shadow: 0 0 20px rgba(0,0,0,.5);
}
```
This creates a nice shadow effect around the element.

---

### 📋 **Tables** 📋
You can also style tables to make them look neat!

```css
.table {
  font-family: "Tempus Sans ITC";
  border-collapse: collapse;
  max-width: 100%;
}

.table th {
  border: 1px solid black;
  font-size: 15px;
  text-align: center;
  padding: 5px;
  background: lightblue;
}

.table td {
  border: 1px solid black;
  font-size: 18px;
  text-align: center;
  padding: 5px;
  background: white;
}
```
This will create a table with blue headers!

---

### 🛠️ **Pseudo-classes** 🛠️
You can change how things look when you hover over them or when they are clicked!

```css
a:hover {
  color: red;
}

button:active {
  background-color: yellow;
}
```
**Explanation**: The link turns red when you hover over it, and the button turns yellow when clicked!

---

### 🔘 **Select & Option Styling** 🔘
You can style dropdowns and their options!

```css
select option:nth-child(odd) {
  background-color: #acd8ff;
}

select option:hover {
  background-color: black;
  color: white;
}
```
**Explanation**: This changes the colors of dropdown options!

---

### 🖍️ **Legend & Fieldset** 🖍️
You can style the borders and colors of forms!

```css
fieldset {
  border-radius: 10px;
  box-shadow: 0 0 10px rgba(0, 0, 0, .3);
  background: #eeeeee;
}

legend {
  background: #ffffff;
  padding: 3px;
  border: 1.5px groove threedface;
  text-shadow: 1px 1px 2px rgba(0, 0, 0, .3);
  font-weight: bold;
}
```
**Explanation**: This will style the form to make it look neat and clean!

---

### 🌈 **Colors and Gradients** 🌈
You can make things colorful with gradients!

```css
body {
  background: linear-gradient(to right, red, yellow);
}
```
This makes a smooth gradient from red to yellow in the background.

---

### 🧵 **Text Effects** 🧵
Add some fun text effects like shadows and bold styles!

```css
h1 {
  text-shadow: 2px 2px 5px rgba(0, 0, 0, .3);
  font-weight: bold;
}
```
This will give your text a cool shadow effect!

---

### 📱 **Responsive Design** 📱
Make your website look good on phones, tablets, and computers!

```css
@media (max-width: 600px) {
  body {
    background-color: lightblue;
  }
}
```
This changes the background color when the screen is small!

---

### 🔲 **Icons in CSS** 🔲
Icons can make things more fun and useful! You can add icon libraries like **Font Awesome** for cool pictures.

```css
button {
  background: url('https://example.com/icon.png') no-repeat left center;
  padding-left: 30px;
}
```
This adds an icon to the button.

---

### 🧩 **Animations** 🧩
You can make your website even more fun with animations! 🚀

```css
@keyframes slide {
  0% { transform: translateX(0); }
  100% { transform: translateX(300px); }
}

.animate {
  animation: slide 2s infinite;
}
```
**Explanation**: This will make the element move across the screen!

---

### ✨ **Conclusion** ✨
CSS is super fun and easy to use! You can style your website however you want. Just remember:
- You can change **colors**, **sizes**, and **shapes**.
- You can add **animations** to make things move.
- Use **icons** to make your site more interesting.

Start experimenting and have fun! 🎨🖍️

