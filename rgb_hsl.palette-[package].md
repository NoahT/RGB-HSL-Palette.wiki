# rgb_hsl.palette
rgb_hsl.palette is the package included for generating color palettes. Color palettes apply principles in color theory to generate a set of colors that go well together. These colors that go well together follow a set of rules, dependent on the type of palette generated. Currently, there is support for monochromatic, complementary, analogous, and triadic color palettes. The following sections define the rules for each, as well as the corresponding classes for generating such palettes.

## Palette
All color palettes in this package are subclassed from the abstract class Palette. No examples are directly presented for this class. However, given that Palette serves as the super class to each type of implemented palette, it is important to understand the shared functionality for all palettes, of which the most important components are the starting color and accessing Color references. In order to generate any color palette, a Color reference must be specified during instantiation. This is the color with respect to which all other colors are determined in a color palette. If no color is specified, a default color of (0, 0, 0) in HSL space is used instead.

## Monochromatic
Monochromatic color palettes are color palettes that use only one base color, while allowing the lightness of the base color to change for generating new colors. This palette is useful for creating colors with different shades of the same color. The amount of colors generated and the degree to which each color's lightness will vary is a matter of preference. The current implementation allows for any number of colors to be generated with a uniform change in lightness. In order to create this type of palette, the class MonoChromaticPalette can be used. Suppose we have a primary blue color ((0, 0, 255) in RGB space). We want to generate a monochromatic color palette with three colors total using this as our starting color. The following code exemplifies how to do this.

    Color startingColor = new RGBColor(0, 0, 255); // primary blue
    Palette monoPalette = new MonoChromaticPalette(startingColor, 3); // generate w/ 3 colors total
    System.out.println(monoPalette.getColors()); // "[RGB(0, 0, 255), HSL(240, 1.00, 0.83), HSL(240, 1.00, 0.17)]"

Note that the colors generated are in HSL space. This is largely due to the fact that it is much easier to generate monochromatic color palettes in HSL space instead of RGB space.

## Complementary
Complementary color palettes consist of two colors, where the generated color is the color that directly opposes the starting color on a color wheel. In other terms, the color generated will be the color with the same amount of saturation and lightness, with a maximal difference in hue. This happens when there exists a 180 degree difference in hue between the starting color and the generated color. If we want to generate a complementary color palette based off the primary color blue, the following code will allow us to do so.

    Color startingColor = new RGBColor(0, 0, 255); // primary blue
    Palette compPalette = new ComplementaryPalette(startingColor); // generate w/ 2 colors total
    System.out.println(compPalette.getColors()); // "[RGB(0, 0, 255), HSL(60, 1.00, 0.50)]"

## Analogous
Analogous color palettes are color palettes with a total of three colors (including the starting color). The two colors generated in an analogous color palette are placed symmetrically around the starting color on the color wheel. In other words, saturation and lightness are kept the same, while an equal amount of hue is added and subtracted from the starting color in order to generate the two other colors. Having a small degree of offset for analogous color palettes yields colors with a similar base color, whereas a large degree of offset will yield colors with contrasting base colors. For instance, the following code snippet allows us to generate an analogous color with similar base colors palette based on the additive primary color blue.

    Color startingColor = new RGBColor(0, 0, 255); // primary blue
    Palette analPalette = new AnalogousPalette(startingColor, 10); // generate w/ similar base color
    System.out.println(analPalette.getColors()); // "[RGB(0, 0, 255), HSL(250, 1.00, 0.50), HSL(230, 1.00, 0.50)]"

Having a maximal offset yields a triadic color palette, which is discussed below.

## Triadic
A triadic color palette, otherwise known as a split-complementary color scheme, is a form of an analogous color palette where a maximal offset between colors is presented on the color wheel. A total of three colors are generated, where the saturation and lightness of all three colors are the same, yet the difference in hue for each color is 120 degrees. A triadic color palette provides the maximum difference in the base colors generated, yielding strong contrast between three colors. The following code generates a triadic color palette with the additive primary color blue, which generates additive primary colors red and green.

    Color startingColor = new RGBColor(0, 0, 255); // primary blue
    Palette triPalette = new TriadPalette(startingColor); // generate w/ maximal difference in base color
    System.out.println(triPalette.getColors()); // "[RGB(0, 0, 255), HSL(0, 1.00, 0.50), HSL(120, 1.00, 0.50)]"