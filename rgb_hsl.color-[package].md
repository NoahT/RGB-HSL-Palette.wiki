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

## RGBColor
One of the color spaces currently implemented is RGB space, which describes a color by quantifying the amount of each additive primary color it is composed of. The amount of each additive primary color is enclosed by integers on the range [0, 255]. This range is largely influenced by the ability to describe hex color codes with two orders of magnitude in base sixteen for each primary color (in the form #rrggbb). In order to maintain closure for adding elements in RGB space, modulo operations are used when changing the amount of each additive primary color. For instance, suppose the amount of red were quantified at the value 400. We should expect the following our color to yield the value 144 instead. The following code exemplifies this.

    RGBColor rgbRed = new RGBColor(255, 0, 0);
    System.out.println(rgbRed.getRed()); // "255"
    rgbRed.setRed(400); // outside of expected range.
    System.out.println(rgbRed.getRed()); //"144"

## HSLColor
The other color space currently implemented is HSL space, which describes color by its hue (base color), saturation (color intensity), and lightness (degree of brightness) levels. Hue is enclosed on the range [0, 360], whereas the values for saturation and lightness are enclosed on the range [0, 1]. Just like with additive primary colors in RGB space, any values for hue that are not in the expected range undergo modulo operations. For instance, if the amount of hue were set at 400, we should expect our color to yield 40 instead. The following code exemplifies this.

    HSLColor hslColor = new HSLColor(0, 1.00, .50);
    System.out.println(hslColor.getHue()); // "0"
    hslColor.setHue(400); // outside of expected range.
    System.out.println(hslColor.getHue()); // "40"

If the amount of lightness or saturation were set outside of the expected range, the resulting value is set to the closest boundary point. For instance, setting the lightness at a value of 1.2 would yield 1.0, and setting the saturation at a value of -.5 would yield 0.0. The following code exemplifies this.

    HSLColor hslColor = new HSLColor(0, 0.50, 0.50);
    System.out.println(hslColor.getSaturation()); // "0.50"
    System.out.println(hslColor.getLightness()); // "0.50"
    hslColor.setSaturation(1.2); // outside of expected range.
    hslColor.setLightness(-.50); // outside of expected range.
    System.out.println(hslColor.getSaturation()); // "1.0"
    System.out.println(hslColor.getLightness()); // "0.0"