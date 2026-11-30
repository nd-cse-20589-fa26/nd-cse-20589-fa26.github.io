---
title: "Slides 31: HTML, CSS"
description: "HTML, CSS"
author: Peter Bui
keywords: lecture,sos,html,css
url: https://pnutz.h4x0r.space/courses/cse.20589.fa26/slides31.html
theme: domer-slides
---

<!-- _class: lead -->

# CSE 20589

## HTML, CSS

---

# HTML, CSS: <span class="gold">Questions</span>

<div class="float-right">

<img src="https://thumb.wikimedia.org/wikipedia/commons/thumb/1/10/CSS3_and_HTML5_logos_and_wordmarks.svg/960px-CSS3_and_HTML5_logos_and_wordmarks.svg.png" width="350px">

</div>

<div class="font-large">

1. What is a <strong class="special">web application</strong>?

2. What is a <strong class="comment">web page</strong>?

3. What is a <strong class="success">web site</strong>?

4. What is <strong class="warning">HTML</strong>?

5. What is <strong class="info">CSS</strong>?

</div>

---

<!-- _class: lead -->

# HTML

---

# HTML: <span class="gold">Overview</span>

<div class="float-right">

<img src="https://thumb.wikimedia.org/wikipedia/commons/thumb/6/61/HTML5_logo_and_wordmark.svg/960px-HTML5_logo_and_wordmark.svg.png" width="300px">

</div>

<strong class="warning">Hypertext Markup Language (HTML)</strong> is a <strong
class="special">declarative language</strong> that define the various parts of
a <strong class="comment">web page</strong>.

- A <strong class="warning">HTML</strong> document is **plain text** just like
  <strong class="success">Python</strong>.

- A <strong class="warning">HTML</strong> document consists of various <strong
  class="special">tags</strong> that define the different sections of a
  <strong class="comment">web page</strong>.

    - Usually these <strong class="special">tags</strong> come in pairs:
      `<tag>...</tag>`

    - These <strong class="special">tags</strong> are the instructions that
      tell the <strong class="info">client</strong> (ie. *web browser*) how to
      **structure** the content.

    - These <strong class="special">tags</strong> are like <strong
      class="primary">objects</strong> and contain <strong
      class="info">attributes</strong>.

---

# HTML: <span class="gold">Document</span>

<div class="columns">

<div>

Every <strong class="warning">HTML</strong> document should contain the
following <strong class="special">tags</strong>:


1. `<html>`: Document

2. `<head>`: Document header

3. `<body>`: Document content

</div>

<div>

```html
<!DOCTYPE html>
<html>
<head>
</head>
<body>
<!-- First Document! -->
Hello, World!
</body>
</html>
```

</div>

</div>

---

# HTML: <span class="gold">Header</span>

The <strong class="special">header</strong> contains <strong
class="info">meta-data</strong> (ie.  *information*) about the <strong
class="warning">HTML</strong> document:

```html
<head>
<title>My Awesome Web Page!</title>
<meta name="author" content="pbui" />
<meta name="description" content="Totes cool web page" />
</head>
```

<br>

<div class="alert info-bg centered">

Most of this **meta-data** is not visible<br>(ie. *displayed on the <strong
class="comment">web page</strong>*) to the user.

</div>

---

# HTML: <span class="gold">Body</span>

The <strong class="special">body</strong> contains the contents of the <strong
class="warning">HTML</strong> document:

```html
<body>
<h1>Hello, World!</h1>

<p>My name is Peter Bui.  I love programming in Python!</p>

<img src="https://yld.me/pkGA">
</body>
```

---

# HTML: <span class="gold">Text</span>

We can **structure** text in a variety of ways:

```html
<h1>Hello, World!</h1>                      <!-- Heading 1 -->

<p>                                         <!-- Paragraph with emphasized and strong text -->
The <em>world</em> is not <strong>enough</strong>
</p>

<hr />                                      <!-- Horizontal rule -->

<p>Here is some <code>Python</code>:</p>

<br />                                      <!-- Line break -->

<pre>                                       <!-- Preformatted text -->
print('Hello, World')
</pre>
```

---

# HTML: <span class="gold">Images</span>

We can embed <strong class="special">images</strong> into a <strong
class="warning">HTML</strong> document:

```html
<img src="https://yld.me/pkGA" alt="Software Systems">
```

Note, <strong class="special">tags</strong> can have <strong
class="info">properties</strong> or <strong class="info">attributes</strong>
that are specified in the form of **key, value pairs**:

```html
<tag property="value">
```

---

# HTML: <span class="gold">Links</span>

We can create <strong class="special">links</strong> to other <strong
class="warning">HTML</strong> documents:

```html
<a href="https://www.nd.edu/">University of Notre Dame</a>
```

Additionally, we can wrap other <strong class="special">tags</strong> around these
<strong class="special">anchor tags</strong>:

```html
<a href="https://pnutz.h4x0r.space/courses/cse.20589.fa26/">
<img src="https://yld.me/pkGA" alt="Software Systems">
</a>
```

---

# HTML: <span class="gold">Lists</span>

<div class="columns">

<div>

We can do <strong class="special">ordered lists</strong>:

```html
<ol>
<li>Item 0</li>
<li>Item 1</li>
<li>Item 2</li>
</ol>
```

</div>

<div>

We can do <strong class="special">unordered lists</strong>:

```html
<ul>
<li>Item 0</li>
<li>Item 1</li>
<li>Item 2</li>
</ul>
```

</div>

</div>

---

# HTML: <span class="gold">Tables</span>

We can also organize information into <strong class="special">tables</strong>:

```html
<table>
<thead>                                 <!-- Table Headers -->
    <th>Column 1</th>
    <th>Column 2</th>
</thead>
<tbody>                                 <!-- Table Body -->
<tr>                                    <!-- Row 0 -->
    <td>A1</td>                         <!-- Cell 0, 0 -->
    <td>A2</td>                         <!-- Cell 0, 1 -->
</tr>
</tbody>
</table>
```

---

# HTML: <span class="gold">Forms</span>

To enable interaction with our <strong class="danger">back-end</strong>, we can
create <strong class="special">forms</strong>:

```html
<form action="/greeting" method="get">
    <label for="name">Name:</label>                                 <!-- Text Field -->
    <input type="text" name="name" placeholder="Name to greet..." value="{name}">
    <button type="submit">Greet!</button>
</form>

<form action="/greeting" method="post">
    <label for="Greeting">Greeting:</label>
    <select name="greeting">                                        <!-- Dropdown selection -->
        <option>Hey</option>
        <option>Sup</option>
        <option>Yo</option>
    </select>
    <button type="submit">Update!</button>
</form>
```

---

# Example: [greeting.py]

> Modify the [hello_app.py] from [Slides 27] to return a <strong
> class="warning">HTML</strong> form.

1. Modify `do_METHOD` to return `text/html` rather than `text/plain`.
2. Implement `render_template`.
3. Write `greeting.html`.
4. Use `render_template` in `greet`.

[Slides 27]: slides27.html
[greeting.py]: https://github.com/nd-cse-20589-fa26/examples/blob/master/slides31/greeting.py
[hello_app.py]: https://github.com/nd-cse-20589-fa26/examples/blob/master/slides27/hello_app.py

---

# Example: [doornote.py]

> Modify the [doornote.py](https://github.com/nd-cse-20589-fa26/examples/blob/master/slides30/doornote.py) from [Slides 30] to provide a <strong
> class="warning">HTML</strong> form to post new messages and to update
> existing ones.

<br>

## Brainstorm

1. What methods should we add to `Database` to support viewing and updating a
   specific `Message`?

    - How can a `Message` <strong class="special">dataclass</strong> be useful?
    - What new <strong class="warning">SQL</strong> statements do we need?

2. How can we support both <strong class="warning">HTML</strong> and <strong
   class="info">JSON</strong> from the same **endpoint**?

[doornote.py]: https://github.com/nd-cse-20589-fa26/examples/blob/master/slides31/doornote.py
[Slides 30]: slides30.html

---

# HTML: <span class="gold">Divisions and Spans</span>

To define **blocks** of content, we can use <strong
class="special">divisions</strong>:

```html
<div>Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod
tempor incididunt ut labore et dolore magna aliqua.</div>
```

To define **inline groups** of content, we can use <strong
class="special">spans</strong>:

```html
<div>Lorem ipsum dolor sit amet, <span>consectetur adipiscing elit</span>, sed
do eiusmod tempor incididunt ut labore et dolore magna aliqua.</div>
```

---

# HTML: <span class="gold">Styles</span>

One <strong class="info">property</strong> you can add to a <strong
class="special">tag</strong> is the `style` <strong
class="info">property</strong>:

```html
<div style="text-align: center;">

Lorem ipsum dolor sit amet, <span style="font-weight: bold;">consectetur
adipiscing elit</span>, sed do eiusmod tempor incididunt ut labore et dolore
magna aliqua.

<div>
```

---


<!-- _class: lead -->

# CSS

---

# CSS: <span class="gold">Overview</span>

<strong class="info">Cascading Style Sheets (*CSS*)</strong> is another
formatting language that modifies the layout and appearance of your <strong
class="warning">HTML</strong> document.

- <strong class="warning">HTML</strong> specifies the **structure**, while
  <strong class="info">CSS</strong> modifies the **appearance** of different
  <strong class="special">tags</strong> (ie. *<strong
  class="special">elements</strong>*).

- To use <strong class="info">CSS</strong>, we apply `styles` to the different
  <strong class="special">elements</strong> in the <strong
  class="warning">HTML</strong> document.

---

# CSS: <span class="gold">Rules</span>

<strong class="info">CSS</strong> `styles` or `rules` are structured in the following manner:

<br>

<div class="centered">

<img src="static/img/slides31-css-rules.svg">

</div>

- The <strong class="caution">selector</strong> defines what <strong
  class="special">elements</strong> the <strong class="info">CSS</strong> rule
  applies to.  This can be the name of a <strong class="special">tag</strong>,
  a <strong class="primary">class</strong>name (ie. `.class`), or even an
  <strong class="success">id</strong> (ie. `#id`).

- Each <strong class="comment">declaration</strong> consists if a <strong
  class="info">property</strong> name and the corresponding **value**.

---

# CSS: <span class="gold">Selectors</span>

<strong class="caution">Selectors</strong> specify what the <strong
class="info">styles</strong> apply to:

1. Applies to all instances of the specified <strong class="special">tag</strong>:

    ```css
    p { color: blue; }
    ```

2. Applies to all instances of a <strong class="primary">class</strong>:

    ```css
    .headline { font-size: 48pt; }
    ```

3. Applies to a specific instance by <strong class="success">identifier</strong>:

    ```css
    #content { margin: 10px; }
    ```

---

# CSS: <span class="gold">Inline Styles</span>

We can modify a <strong class="special">tag</strong> or <strong
class="special">element</strong> by specifying `style` as an attribute:

```html
<!-- Change background and foreground colors -->
<div class="background: blue; color: yellow;">
Go Irish!
</div>
```

---

# CSS: <span class="gold">Internal / External Styles</span>

We can specify multiple <strong class="info">CSS</strong> **rules** using the `style` tag:

```html
<style>
p  { color: #ff9900; }
h1 { font-size: 48pt;}
</style>
```


We can also link to external <strong class="info">CSS</strong> files:

```html
<link href="static/css/domer.css" rel="stylesheet">
```

---

# CSS: <span class="gold">Cascading</span>

When we have multiple <strong class="info">styles</strong> being applied:

- <strong class="special">Tags</strong> inherit properties from <strong
  class="success">parent</strong> and these <strong
  class="info">styles</strong> **accumulate**.

- When there is a <strong class="danger">conflict</strong>, then the <strong
  class="special">nearest ancestor style</strong> wins.

- If there is a <strong class="special">directly applied style</strong>, then
  that takes precedence.

<div class="alert success-bg centered">

**Inline** > **ID selector** > **class selector** > **tag selector**

</div>
