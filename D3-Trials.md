# SVG & Canvas

Canvas works with pixels and SVG (Scalable Vector Graphics) works with math. SVG, also called a vector, is that it can be endlessly big.

XML-based: looks like html
Works with CSS

Code example
```js
<circle
  cx="120"
  cy="120"
  r="100"
/>
```
Most of the time, you don't have to make all the shapes by yourself, but D3 will do it for you.

Things to keep in mind while coding D3:
- The order of elements matter 

# D3
D3.js is a JavaScript library for manipulating documents based on data. D3 helps you bring data to life using HTML, SVG and CSS.

Example: make a bar chart the color of the eyes that are shown in the data.

At this moment, D3@6 is the newest version. Always check the version of D3 in your data.

# Let's make a face
To get know with the functions of D3, I started to exercise with a video from Curran Kelleher, called [Let's Make a Face!](https://www.youtube.com/watch?v=-RQWC4I2I1s&ab_channel=CurranKelleher)
```js
import { select } from 'd3';

const svg = select('svg');
svg.style('background-color', 'red');
```

We're going to write code about the size and position of the circle we make. This is possible in very much different ways. To see the difference between the methods, I've wrote them down:
Option 1
```js
circle.attr('r', 500/2);
circle.attr('cx', 960/2);
circle.attr('cy', 500/2);
```
Giving value to individual lines.

Option 2
```js
const width = 960;
const height = 500;

circle.attr('r', height/2);
circle.attr('cx', width/2);
circle.attr('cy', height/2);
```
Create variables so you can change the values faster when you're working on a bigger project.

Option 3 
Because we already have this line of code in our HTML `<svg width="960" height="500"></svg>` we can give that value to our variables. It's defined already in HTML, so we don't need to define it another time in JS.
```js
const width = svg.attr('width');
const height = svg.attr('height');

circle.attr('r', height/2);
circle.attr('cx', width/2);
circle.attr('cy', height/2);
```
`width` and `height` are both strings at the moment. So to change theme into numbers, you can add `parseFloat()`. But it's easier to add a `+` before the svg, this will also turn the string intro a number. It would look something like this:
```js
const width = +svg.attr('width');
const height = +svg.attr('height');

circle.attr('r', height/2);
circle.attr('cx', width/2);
circle.attr('cy', height/2);
```

We see in the code three times the `circle.attr`. When we use the method chain, the code will look something like this:
```js
const circle = svg.append('circle')
  .attr('r', height/2)
  .attr('cx', width/2)
  .attr('cy', height/2);
```
On this way, we can give a lot more values to the circle. For example a fill and stroke:
```js
const circle = svg.append('circle')
  .attr('r', height/2)
	.attr('cx', width/2)
	.attr('cy', height/2)
	.attr('fill', 'yellow')
	.attr('stroke', 'black');
```

D3 had a lot of functions in it. You need to import them when you want them to use. So for this example, we need the "arc" function. [This](https://github.com/d3/d3/wiki) is the link of D3js.org.

The total code will look
```js
// import the d3 possibilities
import { select, arc } from 'd3';

// Pick the SVG element from HTML
const svg = select('svg');

// Control the width and height with one variable
const width = +svg.attr('width'); 
const height = +svg.attr('height');

const g = svg.append('g')
	.attr('transform', `translate(${width/2}, ${height/2})`);

// Big, yellow circle
const circle = g.append('circle')
  .attr('r', height/2)
	.attr('fill', 'yellow')
	.attr('stroke', 'black');

// Eye variables
const eyeSpacing = 80;
const eyeYOffset = -50;
const eyeRadius = 30;
const eyebrowWidth = 60;
const eyebrowHeight = 15;

const eyesGroup = g.append('g')
	.attr('transform', `translate(0, ${eyeYOffset})`);

const leftEye = eyesGroup.append('circle')
  .attr('r', eyeRadius)
	.attr('cx', - eyeSpacing)

const rightEye = eyesGroup.append('circle')
  .attr('r', eyeRadius)
	.attr('cx', + eyeSpacing)

const leftEyebrow = eyesGroup.append('rect')
	.attr('x', -eyeSpacing - eyebrowWidth/2 )
	.attr('y', -60)
	.attr('width', eyebrowWidth)
	.attr('height', eyebrowHeight);

const rightEyebrow = eyesGroup.append('rect')
	.attr('x', eyeSpacing - eyebrowWidth/2 )
	.attr('y', -60)
	.attr('width', eyebrowWidth)
	.attr('height', eyebrowHeight);

const mouth = g.append('path')
	.attr('d', arc()({
    innerRadius: 120,
  	outerRadius: 150,
  	startAngle: Math.PI / 2,
  	endAngle: Math.PI * 3 / 2
        })
       )
```