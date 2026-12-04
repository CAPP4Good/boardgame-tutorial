# Board Game Quickstart: HTML, CSS and JavaScript

This is a guide for a Python programmer who wants to build their first web page and turn it into a game. You will learn the three languages every web page is made of: HTML, CSS and JavaScript (all three are explained below).

We will build **Party Path**, a board game for two players that runs in the browser. Players roll the dice, move along a path of 24 squares, and do what the square says: tell a story, sing a song, go back two squares. The squares are the fun part, and in the last step the players can rewrite them while they play.

The game is based on [Microuniverso](https://github.com/cev2030/microuniverso), a board game made as a wedding gift. All of it lives in one HTML file.

There is nothing to install. Every example in this folder is a single `.html` file, and you run it by double-clicking it.

## What You Need

- A web browser. Chrome or Firefox work best.
- A text editor. [VS Code](https://code.visualstudio.com/) is a good choice, but any editor works.

The way you work is a little different from Python:

1. Edit the `.html` file in your editor and save it.
2. Refresh the page in the browser (`Cmd+R` on a Mac, `Ctrl+R` on Windows).

Do the small "Try this" exercises directly in the example files. When you are ready to build your own game, copy `ex5.html` to a new file, for example `mygame.html`, and work on that one.

When something breaks, open the browser's developer tools (right-click the page, then **Inspect**) and go to the **Console** tab. JavaScript errors show up there with a line number, the same way a Python traceback does. You can also type JavaScript directly into the Console to try things out, like the Python shell.

## The Three Languages of a Web Page

A web page is written in three languages, and each one has its own job:

| Language | Job | In our game |
|---|---|---|
| **HTML** (HyperText Markup Language) | What is on the page | The board, the squares, the buttons |
| **CSS** (Cascading Style Sheets) | What it looks like | Colors, sizes, the grid, the dice animation |
| **JavaScript** | What it does | Rolling the dice, moving players, the rules |

All three can live in the same file. HTML is the file itself, CSS goes inside a `<style>` tag, and JavaScript goes inside a `<script>` tag.

## Step 1: A Board in Pure HTML and CSS

Open `ex1.html` in your browser. You will see a title, six squares and a button. There is no JavaScript yet, so the button does nothing.

### HTML: Tags

HTML is a tree of **tags**. A tag opens with `<name>` and closes with `</name>`, and everything in between is inside it:

```html
<div class="square bonus">
  <div class="num">2</div>
  Lucky! +1
</div>
```

`div` is a generic box. Here we have a box (the square) that holds a smaller box (the number) and some text. Inside the opening tag you can add **attributes**, like `class="square bonus"`. A class is a label that CSS and JavaScript use to find elements. One element can have more than one class, separated by spaces.

Every page has the same skeleton:

```html
<!DOCTYPE html>
<!--
  ex1.html: a board written by hand in pure HTML and CSS.
  No JavaScript yet. The button does nothing.
  Open it by double-clicking. No installs needed.
-->
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Party Path · Example 1</title>
```

Anything between `<!--` and `-->` is a comment, like `#` in Python. `<head>` holds information about the page, such as the title on the browser tab and the CSS. `<body>` holds what you actually see. A few tags you will use all the time:

- `<h1>` to `<h6>`: headings, from biggest to smallest
- `<p>`: a paragraph
- `<div>`: a generic box
- `<span>`: a generic piece of text inside a line
- `<button>`: a button
- `<input>` and `<textarea>`: places to type

Mozilla keeps a [list of all HTML elements](https://developer.mozilla.org/en-US/docs/Web/HTML/Element) if you want to see the rest.

### CSS: Selectors and Properties

CSS is a list of rules. Each rule picks some elements with a **selector**, then sets **properties** on them:

```css
.square {
  background: #2a2a5e;
  border: 2px solid #44448a;
  padding: 8px;
  min-height: 70px;
  text-align: center;
}
```

Colors can be names like `gold` or codes like `#2a2a5e`. The code gives the amount of red, green and blue, two characters each. An online color picker will give you the code for any color you like.

A selector that starts with a dot (`.square`) means "every element with the class `square`". A selector with no dot (`h1`, `body`) means "every element of that tag". When two rules set the same property, the more specific rule wins (a class beats a tag name). If both are equally specific, the one written later wins. That is the "cascading" in Cascading Style Sheets:

```css
.start { border-color: limegreen; }
.bonus { border-color: gold; }
.danger { border-color: crimson; }
.end { border-color: hotpink; }
```

So `<div class="square bonus">` gets every property from `.square`, but its border is gold.

The board itself is a **CSS grid**. These three lines turn the board into three columns of equal width, with a 4 pixel gap between squares. `1fr` means one equal share of the free space:

```css
.board {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 4px;
}
```

Try this before you move on: add a seventh square to the HTML, give it a new class, and add a CSS rule for that class with a different border color. Then change `repeat(3, 1fr)` to `repeat(4, 1fr)` and see what happens to the board.

## How Does a Browser Game Work?

Writing 24 squares by hand would be slow, and a board that never changes is not a game. JavaScript fixes both problems.

The [arcade tutorial](../arcade-tutorial-main/README.md) explains the **game loop**: a loop that reads input, updates the state and draws the screen about 60 times per second. A board game does not need that. Nothing moves until a player clicks something, so the browser can simply wait.

In a browser, the loop is run for you. You only write what happens when an **event** arrives, like a click. In pseudocode:

```text
state = initial_state()
render(state)

when the player clicks "roll":
    update the state (roll the dice, move the player)
    render(state)
```

Each part has a clear job:

- `state` is one object that holds everything that can change: where each player is, whose turn it is, the last message.
- `render()` reads the state and writes the HTML for the whole screen.
- An **action** (like `rollDice()`) changes the state and then calls `render()`.

Actions never change the HTML directly, and `render()` never changes the state. If you keep to this rule, the screen always matches the state, and most bugs are easy to find. Microuniverso is built with this same pattern.

## Step 2: Let JavaScript Write the HTML

Open `ex2.html`. Now the board has 24 squares in a snake shape, and the button moves a gold token.

### JavaScript for Python Programmers

JavaScript looks different from Python, but most ideas map one to one:

| Python | JavaScript |
|---|---|
| `x = 5` | `let x = 5;` (can change) or `const x = 5;` (cannot change) |
| list `["a", "b"]`, dict `{"name": "Ana"}` | array `['a', 'b']`, object `{ name: 'Ana' }` |
| `f"Hi {name}"` | `` `Hi ${name}` `` (with backticks) |
| `def roll():` | `function roll() { ... }` |
| `lambda p: p.x` | `p => p.x` |
| `for i in range(n):` | `for (let i = 0; i < n; i++) { ... }` |
| `for i, s in enumerate(squares):` | `for (const [i, s] of squares.entries()) { ... }` |
| `None`, `True`, `and`, `or`, `not` | `null`, `true`, `&&`, `\|\|`, `!` |
| `==` | `===` (always use three equal signs) |

Blocks use curly braces `{ }` instead of indentation, and lines end with a semicolon.

### The Data

The squares are an array of objects. This is the part of the game you will edit the most:

```javascript
const SQUARES = [
  { type: 'start',   title: 'START',        desc: 'Everyone say hi!' },
  { type: 'normal',  title: 'Story time',   desc: 'Tell the funniest thing that happened to you this year.' },
  { type: 'bonus',   title: 'Lucky break',  desc: 'Move forward 1.' },
```

The `type` is used as a CSS class, so the colors from Step 1 still work. The list must have exactly `COLUMNS * ROWS` squares (6 times 4, so 24). If you want more squares, add a row: change `ROWS` to 5 and add 6 squares.

### The Snake Path

The board is a grid of 6 columns and 4 rows. The path goes left to right on the first row, right to left on the second, and so on. `buildPath()` works out the row and column of each square:

```javascript
function buildPath() {
  const path = [];
  for (let row = 0; row < ROWS; row++) {
    for (let i = 0; i < COLUMNS; i++) {
      // even rows go left to right, odd rows go right to left
      const col = (row % 2 === 0) ? i : COLUMNS - 1 - i;
      path.push({ row: row, col: col });
    }
  }
  return path;
}
```

`(condition) ? a : b` is the JavaScript version of Python's `a if condition else b`.

### State, Render, Action

The state is very small for now:

```javascript
const state = {
  position: 0,
  message: 'Roll the dice to start.',
};
```

`render()` loops over the squares and builds one long string of HTML with template literals. Then it puts that string inside the board:

```javascript
function render() {
  let html = '';
  for (const [i, square] of SQUARES.entries()) {
    const spot = PATH[i];
    html += `
      <div class="square ${square.type}" style="grid-row: ${spot.row + 1}; grid-column: ${spot.col + 1}">
        <div class="num">${i}</div>
        ${square.title}
        ${state.position === i ? '<div class="token"></div>' : ''}
      </div>`;
  }
  document.getElementById('board').innerHTML = html;
  document.getElementById('message').textContent = state.message;
}
```

Two new things here:

- `document.getElementById('board')` finds the element with `id="board"` in the HTML. An `id` is like a class, but it must be unique on the page.
- `.innerHTML = html` replaces everything inside that element with our new HTML. `.textContent` does the same with plain text.

The `style` attribute puts CSS directly on one element. `grid-row` and `grid-column` tell the grid where each square goes, which is how the snake shape appears. Grid rows and columns start at 1, not 0, so we add 1.

The action changes the state and calls `render()` again:

```javascript
function rollDice() {
  const roll = Math.floor(Math.random() * 6) + 1;
  state.position = Math.min(state.position + roll, SQUARES.length - 1);
  const square = SQUARES[state.position];
  state.message = `You rolled a ${roll}. ${square.title}: ${square.desc}`;
  render();
}
```

The HTML connects the button to the action with an `onclick` attribute:

```html
<button onclick="rollDice()">ROLL THE DICE</button>
```

At the very end of the script, one call to `render()` draws the board for the first time:

```html
    render();
  </script>
</body>
```

The `<script>` tag goes at the end of `<body>`, after the HTML. The browser reads the page from top to bottom, so a script at the top would look for `board` before it exists, and `getElementById` would return `null`.

## Step 3: Two Players and Three Screens

Open `ex3.html`. Now there is a title screen, two players who take turns, and a screen for the winner.

### Game Modes

The arcade tutorial calls these **game modes**: a menu, the game, a high score table. Only one is active at a time. We keep track of the mode with a `phase` in the state, and the state now lives inside a function so we can create a fresh one for each new game:

```javascript
function newGameState() {
  return {
    phase: 'title',   // 'title' -> 'playing' -> 'won'
    players: [
      { name: 'PLAYER 1', color: 'gold',        position: 0 },
      { name: 'PLAYER 2', color: 'deepskyblue', position: 0 },
    ],
    turn: 0,          // index into players
    message: 'Roll the dice to start.',
    winner: null,
  };
}
let state = newGameState();
```

`render()` picks one function for each phase:

```javascript
function render() {
  const game = document.getElementById('game');
  if (state.phase === 'title') {
    game.innerHTML = renderTitle();
  } else if (state.phase === 'won') {
    game.innerHTML = renderWin();
  } else {
    game.innerHTML = renderGame();
  }
}
```

The `<body>` now holds only one empty box, `<div id="game"></div>`, and JavaScript draws everything inside it, buttons included.

### Turns

We save the number of the last square in a constant, because we use it in many places:

```javascript
const LAST = SQUARES.length - 1;
```

Changing turns is one line. The `%` (remainder) brings us back to player 0 after the last player, so the same code works for three or four players:

```javascript
function nextTurn() {
  state.turn = (state.turn + 1) % state.players.length;
}
```

### Tokens with map, filter and join

Two players can stand on the same square, so each square needs a list of tokens. JavaScript arrays have `filter` and `map`, which work like a list comprehension in Python. `join('')` glues the pieces into one string:

```javascript
const tokens = state.players
  .filter(p => p.position === i)
  .map(p => `<div class="token" style="background: ${p.color}"></div>`)
  .join('');
```

In Python this would be `''.join(f'<div ...>' for p in players if p.position == i)`.

You can also put a template literal inside the `${ }` of another one. `renderGame()` does this to write one line of text for each player at the top of the screen.

Try this: add a third player to `newGameState()` with a new color. You do not need to change anything else.

## Step 4: Squares That Do Things

Open `ex4.html`. Some squares now move you, make you skip a turn, or let you roll again. The dice also spins.

### Effects

Some squares get a new `effect` field. The square stays the same, but now the game knows what to do with it:

```javascript
{ type: 'bonus',   title: 'Lucky break',  desc: 'Move forward 1.', effect: 'forward1' },
```

`applyEffect()` reads the effect with a `switch`, which works like Python's `match`:

```javascript
// Returns true if the same player should roll again.
function applyEffect(effect, player) {
  switch (effect) {
    case 'forward1':
      player.position = Math.min(player.position + 1, LAST);
      break;
    case 'forward2':
      player.position = Math.min(player.position + 2, LAST);
      break;
    case 'back2':
      player.position = Math.max(player.position - 2, 0);
      break;
    case 'skipturn':
      player.skipNext = true;
      break;
    case 'rollagain':
      return true;
  }
  return false;
}
```

Do not forget `break` at the end of each case. Without it, JavaScript keeps running the next case too.

To add your own effect, think of a new name (for example `'swap'`, to swap places with the other player), use it on a square, and add a `case` for it here. Remember to write a `desc` that tells players what happens. For a swap you need the other player, which is `state.players[(state.turn + 1) % state.players.length]`.

### Waiting with setTimeout

If the player moved the instant they clicked, the dice would feel fake. `setTimeout(function, milliseconds)` runs a function later, without freezing the page. Rolling is now split in two. `rollDice()` picks the number and starts the animation:

```javascript
const roll = Math.floor(Math.random() * 6) + 1;
state.lastRoll = roll;
state.rolling = true;
render();                              // draws the spinning dice
setTimeout(() => movePlayer(roll), 600);   // ...then moves 0.6 seconds later
```

`() => movePlayer(roll)` is a function with no arguments, like `lambda: move_player(roll)` in Python. Then `movePlayer()` does the rest: it moves the player, writes the message, calls `applyEffect()`, checks for a winner, and gives the turn to the next player unless the square said "roll again".

While `state.rolling` is true, the button is disabled, so nobody can roll twice. This is also part of the state: `render()` reads `state.rolling` and writes `disabled` on the button.

The dice shows `state.lastRoll || '?'`. In JavaScript, `a || b` gives `b` when `a` is empty or `null`, so the dice shows a question mark before the first roll.

### A CSS Animation

The spin is pure CSS. `@keyframes` describes the animation, and any element with both the `dice` and `rolling` classes plays it:

```css
.dice.rolling {
  animation: spin 0.6s linear;
}

@keyframes spin {
  from { transform: rotate(0deg) scale(1); }
  50%  { transform: rotate(360deg) scale(1.3); }
  to   { transform: rotate(720deg) scale(1); }
}
```

## Step 5: Write Your Own Rules

Open `ex5.html`, press START, and click any square. A window opens where you can rewrite the square. In Microuniverso, players invent the rules as they play, and this editor is how. Now refresh the page and press START again. Your changes are still there.

### The Squares Move into the State

Until now the squares were a constant. Now players can change them, so we put a copy in the state. The original list is renamed `DEFAULT_SQUARES`, so we can restore a square later:

```javascript
function copyDefaultSquares() {
  return DEFAULT_SQUARES.map(square => ({ ...square, edited: false }));
}
```

`{ ...square, edited: false }` makes a copy of the object with one extra field, like `{**square, "edited": False}` in Python.

The "Rule maker" square also gets a new effect, `'createrule'`, which tells the player to click a square and rewrite it.

### A Form

The editor is a small form. It is drawn into a second empty box, `<div id="modal"></div>`, which sits on top of the game. `<label>` gives each box a name, and its `for` attribute points to the `id` of the box it describes:

```html
<label for="title-input">Title</label>
<input id="title-input" maxlength="14" value="${escapeHTML(square.title)}">
<label for="desc-input">What happens here?</label>
<textarea id="desc-input" rows="3" maxlength="200">${escapeHTML(square.desc)}</textarea>
```

When the player clicks **SAVE**, we read what they typed with `.value`:

```javascript
function saveSquare() {
  const square = state.squares[state.editingIndex];
  square.title = document.getElementById('title-input').value.trim() || square.title;
  square.desc = document.getElementById('desc-input').value.trim() || square.desc;
  square.edited = true;
  closeEditor();
}
```

Thanks to `||`, an empty box keeps the old text. Editing changes only the text. If you rename "Lucky break", it still moves you forward 1.

### Never Trust Typed Text

We build the page with `innerHTML`, so anything a player types becomes part of the HTML. If someone names a square `<h1>HUGE</h1>`, the browser would draw a giant heading. A typed `<script>` could do worse. `escapeHTML()` replaces the special characters with codes that the browser shows as plain text (for example, `<` becomes `&lt;`):

```javascript
function escapeHTML(text) {
  return String(text)
    .replaceAll('&', '&amp;')
    .replaceAll('<', '&lt;')
    .replaceAll('>', '&gt;')
    .replaceAll('"', '&quot;');
}
```

Use it every time you put text that could come from a player inside a template literal. In `ex5.html` that includes the player names, so they are ready if you let players type them.

### Saving with localStorage

Every browser gives each page a small place to store text, called `localStorage`. It is like a dict that survives a refresh. It can only hold strings, so we turn the state into JSON (JavaScript Object Notation, a text format for data) first. It is the same idea as `json.dumps` and `json.loads` in Python:

```javascript
function saveState() {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
}
```

Every change already goes through `render()`, so one line at the top of `render()` saves every change:

```javascript
function render() {
  saveState();   // every change goes through render, so this saves every change
```

`loadState()` does the opposite when the page opens. It always starts on the title screen, and it starts a fresh game if the save is broken, if the last game was already over, or if the number of squares in the code changed.

You may notice that `let state = loadState();` comes before the line that defines `loadState()`. In Python that would fail, but JavaScript reads every `function` in the script before it runs anything.

**Important:** while a save exists, the game loads the save, not your code. If you change the players or the text of the default squares and nothing happens, delete the save. Open the Console, run `localStorage.removeItem('party-path')`, and refresh. In your own game, change `STORAGE_KEY` to a name of your own, so it does not share a save with this example.

Each browser keeps its own `localStorage`. A game saved in Chrome will not appear in Firefox, or on a friend's laptop.

## Gameplay Feature Inspo

Here are some ideas to make the game your own:

- Player names: ask for them on the title screen with an `<input>`.
- Pixel art: Microuniverso draws its characters as small images made of colored squares, drawn with code directly in the HTML. Try replacing the round tokens with your own.
- More effects: swap places with another player, send everyone back to start, or jump to a random square.
- Effects in the editor: add a `<select>` (a dropdown) so players can choose the effect of a square, not only its text.
- A "show all rules" button that lists every square and its description below the board.
- Exact finish: a player must land on the last square with the exact number, or bounce back.
- Themes: a board for a birthday, a study group, or a class trivia game.
- A bigger board: change `ROWS`, add squares to the list, and the path adapts.
- Sound: the `Audio` object can play a short sound when someone lands on a square.
- A fancier look: pick a font from [Google Fonts](https://fonts.google.com/) and add CSS animations for the winner screen.

## Next Steps

[MDN Web Docs](https://developer.mozilla.org/en-US/docs/Learn) (Mozilla's documentation site) is the best reference for all three languages. These pages are a good place to start:

- [HTML basics](https://developer.mozilla.org/en-US/docs/Learn_web_development/Getting_started/Your_first_website/Creating_the_content)
- [CSS grid layout](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout)
- [JavaScript first steps](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Scripting)

When you want to see how a finished game handles more details, read the [Microuniverso source](https://github.com/cev2030/microuniverso/blob/main/index.html). It uses the same ideas as these examples, with more styling and pixel art. One difference: instead of an `onclick` on every button, it uses one click handler for the whole page (`document.addEventListener('click', ...)`) and a `data-action` attribute on each button. This is called event delegation, and it is worth learning once your game grows.

Happy Hacking!
