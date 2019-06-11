# rgb_hsl.color
At its core, rgb_hsl serves as a package containing different manners for which color may be represented, as well as functionality for transformations into other representations of color. In this sense, any color represented in this package can be represented by any other classes provided. For instance, suppose there exists the color (255, 0, 0) in RGB space. Instead, we want this color's equivalent in HSL space (based on a color's hue, saturation, lightness). Throughout this page, the necessary components will be introduced in order to accomplish this goal.

## Creating Color instances
All representations for color in rgb_hsl.color stem from an abstract class labeled as *Color*. Since translucency is currently not implemented, any representation for color will always rely on three components. While we may not instantiate with the class Color, it still provides meaningful functionality for these conversions. As a general rule of thumb, abusing this provided functionality for color space conversions is significantly easier, and avoids any unnecessary type casting. For instance, the snippet below contains a selection of code that will instantiate primary red in RGB and HSL space.

    Color rgbRed = new RGBColor(255, 0, 0),
    hslRed = Color.getHSLColor(rgbRed);
    System.out.println(rgbRed); // "RGB(255, 0, 0)"
    System.out.println(hslRed); // "HSL(0, 1.00, 0.50)"

These transformations between color spaces are "invertible", where the same color is guaranteed after converting back to the starting color space.

    Color hslRed = new HSLColor(0, 1.00, 0.50),
    rgbRed = Color.getRGBColor(hslRed);
    System.out.println(rgbRed); // "RGB(255, 0, 0)"
    System.out.println(hslRed); // "HSL(0, 1.00, 0.50)"

Trivially, transformations between the same color space maps any color to itself, where the same color is guaranteed after the transformation. In this sense, since the intended color space is the same, this transformation will always be injective. The following snippet contains an example of this. Once again, the primary color red is represented in RGB space. When getting the resulting color in RGB space, equality is preserved.

    Color rgbRedOne = new RGBColor(255, 0, 0),
    rgbRedTwo = Color.getRGBColor(rgbRedOne);
    System.out.println(rgbRedOne); // "RGB(255, 0, 0)"
    System.out.println(rgbRedTwo); // "RGB(255, 0, 0)"
    System.out.println(rgbRedOne.equals(rgbRedTwo)); // "true"

Currently, there are only two color spaces that are implemented for this library. However, this implies that transitivity is vacuously true.