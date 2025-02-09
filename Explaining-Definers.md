
# Definers
#### MAX_CIRCLES_POLYGONS
- Responsible for defining how many textdraws (points) can be created by circles. By default, the recommended value is 120 as the system uses letters instead of sprites, so the limit is much higher.

#### DEFAULT_CIRCLE_POLYGONS
- This will define the quality of the circle, together with MAX_CIRCLES_POLYGONS they will reduce the spacing and increase the number of points to form a perfect circle, the greater the number, the greater the spacing and the smaller the creation of points.

⚠️ Setting the value 0.0 may mean that the circle is not created completely, if this happens increase the MAX_CIRCLES_POLYGONS as necessary.

#### MAX_CIRCLES_DRAW
- This defines a limit of circles that you can create per player, the current value that is configured is perfect since there is a limit of textdraws in the samp.