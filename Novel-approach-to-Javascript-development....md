Some time ago I discovered the [JSweet framework](http://www.jsweet.org).
JSweet allows me to code in Java and reap the benefits in Javascript. This gives me the type 
safety of Java (plus good tooling support eg. when refactoring code). That's why this project
looks like a Java project (as most source files are written in Java). However, when compiling
the project, JSweet trans-piles my Java code into working Javascript. Using JSweet made
Javascript development so much easier for me!

In this project, JSweet compiles the Java code into a single Javascript file 
(`target/dist/bundle.js`). I use that file in the index page (`src/microanim/index.html`).
The `bundle.js` file works out of the box in my web browser (Tested with chromium 51 and firefox 48).
