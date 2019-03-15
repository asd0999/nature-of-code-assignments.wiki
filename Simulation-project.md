For this weeks simulation project I was inspired by [this](https://www.youtube.com/watch?v=dDsmbwOrHJs) video that I saw  few years ago and was reminded of again when Dan showed us [this firefly simulation](https://ncase.me/fireflies/) in class.

What inspired me about the video was how complex and beautiful behaviors emerged from a physical “particle system” that had limited and simple instructions such as “follow your neighbor” or “copy your neighbor’s light color”

That combined with the firefly experiment gave me the idea to try and emulate how it would look if fireflies synchronized their lighting up. What would the instructions be? What would that effect look like visually?

As I was coding, I wanted to use the setTimeout function to have the particles of my system turn dark after a second once they had been lit up and thats when I ran into a bug which Dan later told me was a bug in Javascript (I have a knack for finding bugs, always). The bug is that setTimeout doesn’t work in ES5 from inside the object class. However, it works when using the ES6 fat arrow syntax for a function ie. ( ) => { }. So once I used that it worked fine! 

Later, I added sound and darkened the background to create a night time scene and I think that adds a nice touch!

Codes [here](https://editor.p5js.org/asd0999/sketches/3C6ZSUs5M)!