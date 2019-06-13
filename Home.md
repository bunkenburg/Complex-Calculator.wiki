# Complex Calculator

## intro

In the teaching of mathematics, the complex numbers are usually presented symbolically as entitites of the form z = a + bi, where a and b are real numbers.

Therefore, students get the idea that complex numbers are _complex_, that means, _put together_. Often, they also think
that they are _complicated_, because that sounds similar to "complex".

But you can also think of a complex number as a single thing: a point on the complex plane (the _Argand_ diagram) or a point on the complex sphere (the _Riemann_ sphere).

Many of the complex number operations and functions become much easier to understand using these visual geometrical models. Simple functions like addition, subtraction, multiplication, or division, and even more sophisticated ones like exponential, logarithm, or the winding number become intuitively obvious. The sphere even provides a way of visualizing ∞, and a neighbourhood of ∞.

Complex Calculator is a program that implements the functions of a usual desk calculator.
It accepts input through its buttons and shows the result on its numerical display, as any normal calculator.
In addition, it accepts input and displays output both geometrically, as points on the complex plane or sphere.
Furthermore, the program can display the action of complex functions interactively. The program is to be used in teaching at high school and university level.

Complex Calculator makes complex numbers simple!


## how to get the program and run it

See https://github.com/bunkenburg/Complex-Calculator/blob/master/README.md

I'd be grateful if you'd email me with any problems.


## modes

The program has four modes:
1. calculating mode
2. z -> f(z) mode
3. z -> |f(z)| mode
4. x -> Re(f(x)) mode.

The mode may be selected from the menu bar of the calculator. When the program first starts up, it is in calculating mode.

![modes menu](https://raw.githubusercontent.com/bunkenburg/Complex-Calculator/master/wiki/modes.png)


### calculating mode

In calculating mode, the program implements the usual functions of a desktop calculator. Complex numbers may be entered geometrically or symbolically, and results are displayed geometrically and symbolically.

In this mode, there are two windows: the calculator itself and the _Complex numbers_. The calculator may be used to enter numbers, operators, and functions in reasonably standard mathematical notation. When = is entered, the expression on the display is evaluated and the result is displayed both on the calculator and as a point on the calculation world. Numbers may also be entered geometrically, by clicking on the calculation world. The Calculation World may be presented as a plane or as a sphere. In either case, the world may be shifted or rotated by selecting _hand_ from the toolbar at the top of the _Complex numbers_ window and then dragging on the window. The effects of moving are undone by clicking the reset icon that looks like a target. Select the pen to enter more numbers geometrically. The button "Clear" (looks like a whitewash brush) erases previously marked numbers.

The operators and functions on the calculator are mainly standard. The ! is the factorial function. It applies only to small natural numbers, and follows the number, e.g.: 5! = 120. The delete button has label "del", and "C" clears the whole display. The complex conjugate of z is conj(z). The number opposite to z on the sphere is opp(z). Re(z) and Im(z) are the real and imaginary parts of z. Exponentiation is written by infix \: e.g. 3\2 = 3*3 = 9. The modulus (or absolute value) of z i |z|. The argument (or angle) of z is arg(z). 

When applying functions, the brackets don't always have to be written: sin z = sin(z). Function application binds stronger than the operators. 

For x, z, i, e, π, and ∞, juxtaposition with no space is multiplication, and binds stronger than anything else. There may be a decimal number before it too. 
So as expected 2 + 3i = 2 + (3*i). You may also expect sin 2πi = sin(2πi) and e\πi = e\(πi) but could be surprised by 3e\πi = (3e)\(πi), not 3 * e\(πi).


### z -> f(z) mode

The z -> f(z) mode may be used to display the action of a complex function interactively.

In this mode, there are three windows: the calculator, the z window, and the f(z) window. The calculator is used to define a function f. (Press "C" in case you need to clear the display.) Define a function by entering in the calculator's display "f(z) = sin z", or any other function. What is displayed must start with "f(z) = " to make sense. Once the function has been defined, points, lines, circle, square, rectangles, and grids may be drawn on the z World. They will be mapped via the defined function f to points on the f(z) world. Select the pen and drag the mouse on the z window to enter an arbitrary line. It will be mapped interactively. Select "Line" and drag to enter a straight line between two points (On the sphere a straight line does not look straight.). Select "Circle" and drag to enter a circle. Drag from the center of the desired circle to any point on its circumference. Similar functions are available for squares and rectangles. Select "Grid" and drag to select a rectangle over which a rectangular grid or net of lines will be drawn. Each of the lines is then mapped to the f(z) window. The effect of f on a neighbourhood becomes visible. As usual, select "Move" and press "Reset" to move the windows and make movements undone. Dragging on the f(z) windows moves it.

Since the shapes are sampled at finitely many points, they may sometimes appear jagged rather than smooth. The sampling may miss interesting points at which the function is undefined or infinite.


### z -> |f(z)| mode

The z -> |f(z)| mode is used to observe the modulus of complex functions.

There are three windows: the calculator, the z window, and the |f(z)| windos. The calulator is used to define a function f as before. The z window is used to specify a square. The |f(z)| window will display the modulus of the function over the specified square. The image on the |f(z)| window may be rotated by dragging on it. A new square may be specified in the z window by selecting "Square" and dragging.

However, since the function is only sampled at finitely many points, the picture is only an approximation. If the function is sampled at a point where the function is undefined (such as ln(0)), the display will represent this by displaying a negative value (clearly indicates something is wrong, because the modulus of any number is non-negative). Try the function f(z) = ln 0 to observe this. If the function is infinite at a sampled point, the |f(z)| window will reflect this by showing a value that exceeds the cube in which the maps are normally fitted. Try the function f(z) = inf to observe this, or f(z) = 1/z over the (initial) square centered exactly on 0. However, in general, even though the function may have undefined points and infinite points on the specified square, the sampling may miss them.


### x -> Re(f(x)) mode

The x -> Re(f(x)) mode is used to observe a function mapped over the real numbers.

In this mode, there are two windows: the calculator and the Re(f(x)) window. Use the calculator to define a function f as before. The Re(f(x)) window will display the function mapped over the real numbers in the standard way. The Re(f(x)) window may be shifted by dragging on it, and you may zoom it. Try the function f(x) = sin x to get the familiar picture of the sin curve.

The picture is not always the picture you expect from real analysis: Try f(x) = ln x. ln applied to a negative real numbers yields a good complex number, and the Re(f(x)) window displays its real part. When the function is infinite or undefined at a point, the picture may reflect this by not drawing a image point. However, since the function is only sampled at finitely many points, such points may be missed. Try f(x) = tan x to see an example of this.


### the _Riemann_ sphere

The _Riemann_ sphere is a neat visualisation of all complex numbers in a simple finite model. In particular we can really see ∞ (Select _hand_ and drag the mouse downwards a little.). The Riemann sphere depicts the _extended complex numbers_, that means the finite complex numbers plus a single infinity. There is no negative infinity (or rather, -∞ = ∞). Infinity is where you get to when you start walking from any point in any direction and keep on walking.

![Riemann sphere](https://raw.githubusercontent.com/bunkenburg/Complex-Calculator/master/wiki/Riemann.png)

The image shows the _Riemann_ sphere, in z -> f(z) with a circle of radius 1 around 0. This circle becomes the equator.
The circle is slightly tilted so that we can see ∞ and a neighbourhood of ∞.

The complex numbers are the points on the surface of the sphere. In the starting position of the sphere (press _target_ to achieve it in case you have rotated the sphere), 0 is the South pole of the sphere, ∞ the North pole, and the equator represents the circle of radius 1 around 0. Check mathematics text books, for example "Complex Analysis" by Ian Stewart and David Tall (Cambridge University Press) for more about the sphere.


### some interesting things to try out

This section gives some initial ideas how to use Complex Calculator. The aim is to develop a thorough intuitive geometric understanding of complex number operations. As exercise, try to explain the geometric effect of certain functions or if someone else defined the function and hides it, try to guess what kind of function it is from observing its effects.

Introducing complex numbers, the most basic questions are: What do the functions Re, Im, mod, and arg do? Using the z -> f(z) mode, the students can be left to discover the answers by themselves. Similarly, they will discover that addition and subtraction on the plane are just like 2d-vector addition and subtraction.

The reciprocal function f(z) = 1/z has the interesting property of mapping the unit circle onto itself and swapping the inside and the outside of it. On the sphere, this means that the equator stays fixed, while the northern and souther hemisphere are swapped over.

In cartography, the world sphere is mapped onto a sheet of paper by the reverse process of the way the plane is mapped onto the Riemann sphere. To remove the distortion, the plane is then mapped onto itself by the natural logarithm. This method is called "stereographic projection".

The sin function maps vertical lines to confocal hyperbolae and horizontal lines to confocal ellipses. After seeing the picture on the f(z) window, the student can propose some theorems like these and prove (or disprove) them.

The squaring function f(z) = z\2 maps the unit circle onto itself, but twice. Try drawing the unit circle by hand, not using the circle button, and observe how fast the image circle develops. After only half a revolution in the z World, the f(z) World circle will already be complete. With higher polynomials like f(z) = z\3 + z\2 + z + 1, simple curves can map onto curves with crossings.

The _Joukovsky_ aerofoil transformation has been used to make aeroplane wings. The function is f(z) = 0.5 * (z + 1/z). Map a circle of roughly radius 1, sitting near, but not quite centered on 0, to get an image that could be the section of an aeroplane wing.

![Joukovsky aerofoil](https://raw.githubusercontent.com/bunkenburg/Complex-Calculator/master/wiki/Joukovsky.png)


The Riemann sphere is always useful to observe a neighbourhood of ∞, but there are some functions that are special in relation to the sphere. The opposite function opp maps each point to the point oppsite it on the sphere. The students could try to discover its definition. It is opp(z) = conj(-1/z).The reciprocal function f(z) = 1/z maps the outside of the unit circle to its inside, but also performs a conjugation.

A _Möbius_ transformation is a function of the form f(z) = (az + b)/(cz + d) for complex numbers a,b,c,d. It may be rewritten as f(z) = a/d * z + b/d, if c = 0, or f(z) = -(ad -bc)/c * 1/(cz + d) + a/c, if c is not 0. _Möbius_ transformations map circles or straight lines onto circle or straight lines. On the sphere, a straight line is no more than a circle crossing ∞, so it's useful to consider them one concept.

The exponential function f(z) = exp z is the inverse of the natural logarithm ln. It can be shown that exp z = e\z and therefore we have exp(x + iy) = exp x * exp(iy), where x and y are real numbers. This conforms to the polar form of a complex number z = r * e\(theta i) where r is z's radius (modulus), and theta is its angle in radians. Therefore vertical lines go to circles around 0 and horizontal lines go to radii from 0 when mapped by exp. In particular, exp is periodic, the period is 2π.

The natural logarithm of a complex number can be expressed in terms of the radius and argument. ln(r * e\(theta i)) = ln r + theta i. This conforms to the Cartesian form x + iy of a complex number. Therefore circles around 0 map onto vertical lines and straight lines through 0 map onto horizontal lines.

These are just some ideas. As soon as you playfully realise that complex numbers needn't be thought of as complex entities, but simple points, their difficulty evaporates!
