This weeks assignment I tried to play around and understand more about inheritance. I wont say I was completely successful as I was not able to achieve the interaction i had in mind but i did get a familiar enough with inheritance to be able to use it in simple use cases in the future.

My objective was to create two classes of particle (black and blue) where the one (blue) would inherit properties from another (black). Everytime the particles from the class would come close, ‘connections’ would be made between them while when particles of the different classes would intersect, their random velocities would become really slow to give the illusion of attraction.

So I prototyped the interaction first with one class, sketch is [here](https://editor.p5js.org/asd0999/sketches/W96pRu3cd)

Then I added another class and the inheritance stuff to it. The idea was that everytime blue and black particle intersect, their speeds become slow and blue particle turns pink and the black particle turns white. But the program is buggy, I dont understand what is going wrong with it. Its defintely something to do with my nested loop

let overlapping = false;
for(let j=num-1; j>=0; j–){
bubbles[i].makeConnection(bubbles[j]);

if (bubbles[i].intersects(fast[j])){
  overlapping = true;
}
if(overlapping){
  bubbles[i].changeColor(255);
  bubbles[i].excite(0.1);
  fast[j].changeColor(255);
  fast[j].excite(0.1);
} else {
  bubbles[i].changeColor(0);
  bubbles[i].excite(3);
  fast[j].changeColor(15); 
  fast[j].excite(3);
}
}

This final sketch is [here](https://editor.p5js.org/asd0999/sketches/0arO3pd-b)