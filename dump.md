
---

## Adding Variables - add the core variables explaining why const and let are used

Variables are used to store and manage data. In this tutorial, we'll use both `const` and `let` for different purposes. `const` is used for variables whose values will not change, and `let` is used for variables that will be reassigned. Understanding when to use each is crucial for writing efficient and bug-free code.

```javascript
const startGameBtn = document.getElementById('startGameBtn');
let numDots = 10;
const dotSize = 20;
// ... (other variables)
```

---

## Create the Dots - this CSS is used:

To visually represent the game elements, we'll use CSS to style the dots. The styling includes setting their position, dimensions, background color, and border radius.

```css
.dot {
  position: absolute;
  width: 20px;
  height: 20px;
  background-color: #6FC5DF;
  border-radius: 8px;
}
```

---

## Loop to Create Multiple Dots

The `placeDots` function utilizes a loop to create multiple dots dynamically. Each dot is appended to the game area (`playGround`), and its position, animation delay, size, and color are randomized for added visual appeal.

```javascript
const placeDots = () => {
  for (let i = 0; i < numDots; i++) {
    // ... (dot creation logic)
  }
};
```

---

## Randomizing Dot Placement

The `placeDots` function also ensures that dots are placed randomly within the game area, preventing a static and predictable layout.

---

## Adding Events to Dots (Including Removing Them)

Each dot is equipped with an event listener – either for a click or touch event. The `dotClick` function handles the logic when a dot is interacted with. If it's a regular dot, it gets removed; if it's a repeater dot, it undergoes visual changes and stays in play.

```javascript
isTouch ? newDot.addEventListener('touchstart', dotClick) : newDot.addEventListener('click', dotClick);
```

---

## Updating the Score

The score is dynamically updated as dots are collected. The `numFound` variable keeps track of the collected dots, and the score display is updated accordingly.

```javascript
myFound.innerHTML = numFound;
```

---

## Timing the Game

The game includes a timer (`clockInterval`) that counts the time played in centiseconds. The `clockCount` function updates the timer display throughout the game.

```javascript
clockInterval = setInterval(clockCount, 10);
```

---

## Game End

When all dots are collected, the `endGame` function is called. It clears the timer interval, visually indicates the end of the game, and re-enables the "Start Game" button for a new round.

```javascript
const endGame = () => {
  clearInterval(clockInterval);
  myTimer.setAttribute('class', 'finished');
  myFound.setAttribute('class', 'finished');
  startGameBtn.removeAttribute('disabled');
};
```

---

## Tidying Up: Adding Animation via a Custom Property

To add a visually appealing touch, the dots undergo a scale animation. This animation is achieved using a custom CSS property and the `dotElement.animate` method.

```javascript
const myAnimation = [
  { transform: "scale(0)" },
  { transform: "scale(2)" },
  { transform: "scale(1)" },
];

const myTiming = {
  duration: 1000,
};

// ...

dotElement.animate(myAnimation, myTiming);
```

---

Congratulations! By following this tutorial, you've created a simple DOM-based game with animated balls. Feel free to experiment with the code, customize the styling, or add additional features to enhance your game further. Happy coding!
