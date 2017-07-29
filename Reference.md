Full reference for canvas API types and classes.   
[[Basic data types|reference#basic-data-types]]
* [[Primitive types|reference#primitive-types]]
* [[Enums and flags|reference#enums-and-flags]]
* [[Structures|reference#structures]]   

[[Public API classes|reference#public-api-classes]]
* [[kStroke|reference#kstroke]]
* [[kGradient|reference#kgradient]]
* [[kPen|reference#kpen]]
* [[kBrush|reference#kbrush]]
* [[kFont|reference#kfont]]
* [[kPath|reference#kpath]]
* [[kBitmap|reference#kbitmap]]
* [[kTextService|reference#ktextservice]]
* [[kCanvas|reference#kcanvas]]
* [[kBitmapCanvas|reference#kbitmapcanvas]]
* [[kContextCanvas|reference#kcontextcanvas]]

All canvas API declarations are wrapped into `k_canvas` namespace.

# Basic data types

## Primitive types

These types defines most basic types with which API operates. By default most of types are derivatives from `c_util` and `c_geometry` types.
```c++
typedef float kScalar;
typedef c_util::pointT<kScalar> kPoint;
typedef c_util::sizeT<kScalar> kSize;
typedef c_util::rectT<kScalar> kRect;
typedef c_util::rectT<int> kRectInt;
typedef c_geometry::mat3x2<kScalar> kTransform;
```
**`kScalar`** defines basic type for storing units. By default it maps to 32-bit IEEE float.   
**`kSize`** defines structure for describing dimensions (`width` and `height`). By default it's derived from `c_util::sizeT` type template.   
**`kRect`** defines structure for describing rectangular area (`left`, `top`, `right` and `bottom`). By default it's derived from `c_util::rectT` type template.   
**`kRectInt`** defines structure for describing rectangular area with integer coordinates. Typicaly it's used for describing part of image data.   
**`kTransform`** represents generic 2D transformation as 3x2 matrix (3 rows by 2 columns). By default it's derived from `c_geometry::mat3x2` type template.   

## Enums and flags

### kExtendType
```c++
enum class kExtendType
{
    Clamp = 0,
    Wrap  = 1
};
```
`kExtendType` enum defines behaviour for gradients and bitmaps outside their bounds.   
* `Clamp`
* `Wrap`

### kStrokeStyle
```c++
enum class kStrokeStyle
{
    Clear      = 0,
    Solid      = 1,
    Dot        = 2,
    Dash       = 3,
    DashDot    = 4,
    DashDotDot = 5,
    Custom     = 6
};
```
`kStrokeStyle` enum defines stroke pattern style for `kStroke` object.   
* `Clear` - stroke operation will not be performed.
* `Solid` - stroke operation will be done using solid line.
* `Dot` - stroke operation will use dot pattern (1, 1).
* `Dash` - stroke operation will use dash pattern (3, 1).
* `DashDot` - stroke operation will use dash-dot pattern (3, 1, 1, 1).
* `DashDotDot` - stroke operation will use dash-dot-dot pattern (3, 1, 1, 1, 1, 1).
* `Custom` - stroke operation will use custom pattern.

Result of applying different stroke styles can be seen in [[stroke styles and pens example|examples#7-stroke-styles-and-pens]].

### kCapStyle
```c++
enum class kCapStyle
{
    Flat   = 0,
    Square = 1,
    Round  = 2
};
```
`kCapStyle` enum defines cap style for line ends or dashes within line stroke pattern.   
* `Flat` - flat cap.
* `Square` - square cap.
* `Round` - round cap.

Result of applying different cap styles can be seen in [[stroke styles and pens example|examples#7-stroke-styles-and-pens]].

### kLineJoin
```c++
enum class kLineJoin
{
    Miter = 0,
    Bevel = 1,
    Round = 2
};
```
`kLineJoin` enum defines style of line join between multiple line segments.   
* `Miter` - miter join.
* `Bevel` - bevel join.
* `Round` - round join.

Result of applying different line joins can be seen in [[stroke styles and pens example|examples#7-stroke-styles-and-pens]].

### kBrushStyle
```c++
enum class kBrushStyle
{
    Clear          = 0,
    Solid          = 1,
    LinearGradient = 2,
    RadialGradient = 3,
    Bitmap         = 4
};
```
`kBrushStyle` enum defines brush style and affects behaviour of fill operation. It's not explicitly used to construct brush objects.   
* `Clear` - fill operation will not be performed by brush of that type.
* `Solid` - fill operation will be performed using solid color.
* `LinearGradient` - fill operation will be performed using linear gradient. Gradient colors are defined by `kGradient` object.
* `RadialGradient` - fill operation will be performed using radial gradient. Gradient colors are defined by `kGradient` object.
* `Bitmap` - fill operation will be performed using bitmap iamge (pattern).

Result of applying solid color brush can be seen in [[basic filled shapes example|examples#2-basic-filled-shapes]]. Result of applying different gradient brushes can be seen in [[gradients and gradient brushes example|examples#6-gradients-and-gradient-brushes]]. Result of applyign bitmap brush can be seen in [[bitmaps example|examples#5-bitmaps]].

### kFontStyle
```c++
struct kFontStyle
{
    enum Style {
        Bold          = 0x01,
        Italic        = 0x02,
        Underline     = 0x04,
        Strikethrough = 0x08
    };
};
```
`kFontStyle` flags set defines style flags for font object.   
* `Bold` - font will be **bold**.
* `Italic` - font will be *italic*.
* `Underline` - underlined font.
* `Strikethrough` - striked out font.

Result of applying different flags to font can be seen in [[text and fonts example|examples#3-text-and-fonts]].

### kTextOrigin
```c++
enum class kTextOrigin
{
    Top      = 0,
    BaseLine = 1
};
```
`kTextOrigin` enum defines origin point for single line text output.   
* `Top` - origin point treated as top (top-left corner of the first glyph will be located at origin).
* `BaseLine` - origin point treated as point at font baseline.

### kBitmapFormat
```c++
enum class kBitmapFormat
{
    Color32BitAlphaPremultiplied = 1,
    Mask8Bit                     = 2
};
```
`kBitmapFormat` enum defines format and color components layout for bitmap data.   
* `Color32BitAlphaPremultiplied` - BGRA 32 bit color (8 bit per component) with colors premultiplied by alpha value.
* `Mask8Bit` - single channel 8 bit mask (alpha channel only).

### kTextFlags
```c++
struct kTextFlags
{
    enum Flags
    {
        Multiline        = 0x01,
        IgnoreLineBreaks = 0x02,
        MergeSpaces      = 0x04,
        UseTabs          = 0x08,
        StrictBounds     = 0x10,
        ClipToBounds     = 0x20,
        Ellipses         = 0x40
    };
};
```
`kTextFlags` flags set defines possible flags for text measurement and output functions.   
* `Multiline` - text might wrap to multiple lines. When this flag is not set text always treated as single line.
* `IgnoreLineBreaks` - ignore line break sequences in text. This flag has effect only with multiline text, when it's set line breaks inside source string are ignored.
* `MergeSpaces` - treat consecutive white space characters as single white space.
* `UseTabs` - account for TAB (0x9) character and use tabulation. When this flag is not set TAB character treated as usual space character.
* `StrictBounds` - indicates that bounds passed to text measurment functions are strict and can not be exceeded.
* `ClipToBounds` - text measurement/output will be clipped to given bounds.
* `Ellipses` - ellipses will be shown at the end of text if it doesn't fit into provided bounds.   

### kTextHorizontalAlignment
```c++
enum class kTextHorizontalAlignment
{
    Left    = 0,
    Center  = 1,
    Right   = 2,
    Justify = 3
};
```
`kTextHorizontalAlignment` enum defines horizontal alignment for multiline text output.
* `Left` - text will be aligned to left side of bounding rectangle.
* `Center` - text will be centered inside bounding rectangle.
* `Right` - text will be aligned to right side of bounding rectangle.
* `Justify` - text will be aligned to both left and right sides of bounding rectangle. This type of alignment affects size of spaces between individual words.   

### kTextVerticalAlignment
```c++
enum class kTextVerticalAlignment
{
    Top    = 0,
    Middle = 1,
    Bottom = 2
};
```
`kTextVerticalAlignment` enum defines vertical alignment for multiline text output.
* `Top` - text will be aligned to top side of bounding rectangle.
* `Middle` - text will be vertically centered inside bounding rectangle.
* `Bottom` - text will be aligned to bottom side of bounding rectangle.   

## Structures
### kColor
```c++
struct kColor
{
    uint8_t r, g, b, a;

    inline kColor();
    inline kColor(const kColor source, uint8_t _a);
    inline kColor(uint8_t _r, uint8_t _g, uint8_t _b, uint8_t _a = 255);

    inline kColor inverse() const;

    inline bool operator==(const kColor color) const;
    inline bool operator!=(const kColor color) const;
    inline bool operator<(const kColor color) const;

    static inline kColor fromHSL(int hue, int saturation, int lightness);
    static kColor fromHSL(kScalar hue, kScalar saturation, kScalar lightness);

    static const kColor Pink;               	//	255 192 203
    static const kColor LightPink;          	//	255 182 193
    static const kColor HotPink;            	//	255 105 180
    static const kColor DeepPink;           	//	255  20 147
    static const kColor PaleVioletRed;      	//	219 112 147
    static const kColor MediumVioletRed;    	//	199  21 133
    static const kColor LightSalmon;        	//	255 160 122
    static const kColor Salmon;             	//	250 128 114
    static const kColor DarkSalmon;         	//	233 150 122
    static const kColor LightCoral;         	//	240 128 128
    static const kColor IndianRed;          	//	205  92  92
    static const kColor Crimson;            	//	220  20  60
    static const kColor FireBrick;          	//	178  34  34
    static const kColor DarkRed;            	//	139   0   0
    static const kColor Red;                	//	255   0   0
    static const kColor OrangeRed;          	//	255  69   0
    static const kColor Tomato;             	//	255  99  71
    static const kColor Coral;              	//	255 127  80
    static const kColor DarkOrange;         	//	255 140   0
    static const kColor Orange;             	//	255 165   0
    static const kColor Yellow;             	//	255 255   0
    static const kColor LightYellow;        	//	255 255 224
    static const kColor LemonChiffon;       	//	255 250 205
    static const kColor LightGoldenrodYellow;	//	250 250 210
    static const kColor PapayaWhip;         	//	255 239 213
    static const kColor Moccasin;           	//	255 228 181
    static const kColor PeachPuff;          	//	255 218 185
    static const kColor PaleGoldenrod;      	//	238 232 170
    static const kColor Khaki;              	//	240 230 140
    static const kColor DarkKhaki;          	//	189 183 107
    static const kColor Gold;               	//	255 215   0
    static const kColor Cornsilk;           	//	255 248 220
    static const kColor BlanchedAlmond;     	//	255 235 205
    static const kColor Bisque;             	//	255 228 196
    static const kColor NavajoWhite;        	//	255 222 173
    static const kColor Wheat;              	//	245 222 179
    static const kColor BurlyWood;          	//	222 184 135
    static const kColor Tan;                	//	210 180 140
    static const kColor RosyBrown;          	//	188 143 143
    static const kColor SandyBrown;         	//	244 164  96
    static const kColor Goldenrod;          	//	218 165  32
    static const kColor DarkGoldenrod;      	//	184 134  11
    static const kColor Peru;               	//	205 133  63
    static const kColor Chocolate;          	//	210 105  30
    static const kColor SaddleBrown;        	//	139  69  19
    static const kColor Sienna;             	//	160  82  45
    static const kColor Brown;              	//	165  42  42
    static const kColor Maroon;             	//	128   0   0
    static const kColor DarkOliveGreen;     	//	 85 107  47
    static const kColor Olive;              	//	128 128   0
    static const kColor OliveDrab;          	//	107 142  35
    static const kColor YellowGreen;        	//	154 205  50
    static const kColor LimeGreen;          	//	 50 205  50
    static const kColor Lime;               	//	  0 255   0
    static const kColor LawnGreen;          	//	124 252   0
    static const kColor Chartreuse;         	//	127 255   0
    static const kColor GreenYellow;        	//	173 255  47
    static const kColor SpringGreen;        	//	  0 255 127
    static const kColor MediumSpringGreen;  	//	  0 250 154
    static const kColor LightGreen;         	//	144 238 144
    static const kColor PaleGreen;          	//	152 251 152
    static const kColor DarkSeaGreen;       	//	143 188 143
    static const kColor MediumSeaGreen;     	//	 60 179 113
    static const kColor SeaGreen;           	//	 46 139  87
    static const kColor ForestGreen;        	//	 34 139  34
    static const kColor Green;              	//	  0 128   0
    static const kColor DarkGreen;          	//	  0 100   0
    static const kColor MediumAquamarine;   	//	102 205 170
    static const kColor Aqua;               	//	  0 255 255
    static const kColor Cyan;               	//	  0 255 255
    static const kColor LightCyan;          	//	224 255 255
    static const kColor PaleTurquoise;      	//	175 238 238
    static const kColor Aquamarine;         	//	127 255 212
    static const kColor Turquoise;          	//	 64 224 208
    static const kColor MediumTurquoise;    	//	 72 209 204
    static const kColor DarkTurquoise;      	//	  0 206 209
    static const kColor LightSeaGreen;      	//	 32 178 170
    static const kColor CadetBlue;          	//	 95 158 160
    static const kColor DarkCyan;           	//	  0 139 139
    static const kColor Teal;               	//	  0 128 128
    static const kColor LightSteelBlue;     	//	176 196 222
    static const kColor PowderBlue;         	//	176 224 230
    static const kColor LightBlue;          	//	173 216 230
    static const kColor SkyBlue;            	//	135 206 235
    static const kColor LightSkyBlue;       	//	135 206 250
    static const kColor DeepSkyBlue;        	//	  0 191 255
    static const kColor DodgerBlue;         	//	 30 144 255
    static const kColor CornflowerBlue;     	//	100 149 237
    static const kColor SteelBlue;          	//	 70 130 180
    static const kColor RoyalBlue;          	//	 65 105 225
    static const kColor Blue;               	//	  0   0 255
    static const kColor MediumBlue;         	//	  0   0 205
    static const kColor DarkBlue;           	//	  0   0 139
    static const kColor Navy;               	//	  0   0 128
    static const kColor MidnightBlue;       	//	 25  25 112
    static const kColor Lavender;           	//	230 230 250
    static const kColor Thistle;            	//	216 191 216
    static const kColor Plum;               	//	221 160 221
    static const kColor Violet;             	//	238 130 238
    static const kColor Orchid;             	//	218 112 214
    static const kColor Fuchsia;            	//	255   0 255
    static const kColor Magenta;            	//	255   0 255
    static const kColor MediumOrchid;       	//	186  85 211
    static const kColor MediumPurple;       	//	147 112 219
    static const kColor BlueViolet;         	//	138  43 226
    static const kColor DarkViolet;         	//	148   0 211
    static const kColor DarkOrchid;         	//	153  50 204
    static const kColor DarkMagenta;        	//	139   0 139
    static const kColor Purple;             	//	128   0 128
    static const kColor Indigo;             	//	 75   0 130
    static const kColor DarkSlateBlue;      	//	 72  61 139
    static const kColor RebeccaPurple;      	//	102  51 153
    static const kColor SlateBlue;          	//	106  90 205
    static const kColor MediumSlateBlue;    	//	123 104 238
    static const kColor White;              	//	255 255 255
    static const kColor Snow;               	//	255 250 250
    static const kColor Honeydew;           	//	240 255 240
    static const kColor MintCream;          	//	245 255 250
    static const kColor Azure;              	//	240 255 255
    static const kColor AliceBlue;          	//	240 248 255
    static const kColor GhostWhite;         	//	248 248 255
    static const kColor WhiteSmoke;         	//	245 245 245
    static const kColor Seashell;           	//	255 245 238
    static const kColor Beige;              	//	245 245 220
    static const kColor OldLace;            	//	253 245 230
    static const kColor FloralWhite;        	//	255 250 240
    static const kColor Ivory;              	//	255 255 240
    static const kColor AntiqueWhite;       	//	250 235 215
    static const kColor Linen;              	//	250 240 230
    static const kColor LavenderBlush;      	//	255 240 245
    static const kColor MistyRose;          	//	255 228 225
    static const kColor Gainsboro;          	//	220 220 220
    static const kColor LightGrey;          	//	211 211 211
    static const kColor Silver;             	//	192 192 192
    static const kColor DarkGray;           	//	169 169 169
    static const kColor Gray;               	//	128 128 128
    static const kColor DimGray;            	//	105 105 105
    static const kColor LightSlateGray;     	//	119 136 153
    static const kColor SlateGray;          	//	112 128 144
    static const kColor DarkSlateGray;      	//	 47  79  79
    static const kColor Black;              	//	  0   0   0
};
```
`kColor` structure is used to specify RGBA color values with 8 bits per each color component. This is primary type for passing color information to kcanvas API.

**Fields**

* `r` - red component value.   
* `g` - green component value.   
* `b` - blue component value.   
* `a` - alpha value.

**Built in constant values**

There are several built-in named constant color values. These are standard CSS3 X11 colors.   

**Methods**

```c++
kColor()
```
Construct opaque black color (0, 0, 0, 255).

```c++
kColor(const kColor source, uint8_t _a)
```
Construct color from existing one with different alpha value.

```c++
kColor(uint8_t _r, uint8_t _g, uint8_t _b, uint8_t _a = 255)
```
Construct color by specifying individual components values as `_r`, `_g`, `_b` and `_a` parameters.

```c++
kColor inverse() const
```
Returns inverse color.

```c++
kColor fromHSL(int hue, int saturation, int lightness)
```
Returns color baseed on `hue`, `saturation` and `lightness` values. Hue value should be in range 0 - 360. Saturation and lightness values should be in range 0 - 100.

```c++
kColor fromHSL(kScalar hue, kScalar saturation, kScalar lightness)
```
Floating point version of previos `fromHSL` function. All values should be in range 0 - 1.

### kColorReal
```c++
struct kColorReal
{
    kScalar r, g, b, a;

    inline kColorReal();
    inline kColorReal(const kColor color);
    inline kColorReal(float _r, float _g, float _b, float _a = 1.0f);

    inline operator kColor() const;
};
```
`kColorReal` is a helper struct, it is used to specify RGBA color values with 32 bit float components in 0 - 1 range. Purpose of this structure is to make conversion between integer and float color representations easier.

### kGradientStop
```c++
struct kGradientStop
{
    kColor color;
    kScalar position;

    kGradientStop(const kColor _color, kScalar _position);
};
```
`kGradientStop` structure is used to specify gradient stop points for `kGradient` object.

**Fields**

* `color` - color value at given gradient stop position.   
* `position` - gradient stop position, must be within 0 - 1 range.

**Methods**

```c++
kGradientStop(const kColor _color, kScalar _position)
```
Construct gradient stop with specified values.

### kFontMetrics
```c++
struct kFontMetrics
{
    kScalar ascent;
    kScalar descent;
    kScalar height;
    kScalar linegap;
    kScalar underlinepos;
    kScalar underlinewidth;
    kScalar strikethroughpos;
    kScalar strikethroughwidth;
    kScalar capheight;
    kScalar xheight;
};
```
`kFontMetrics` structure is used to retrieve information about different font metrics.

**Fields**

* `ascent` - font size above base line.   
* `descent` - font size below base line.   
* `height` - total font height (equals to ascent + descent).   
* `linegap` - extra distance between lines of text (usually this is 0).   
* `underlinepos` - line position for underlined text.   
* `underlinewidth` - width of underline line.   
* `strikethroughpos` - position of strikethrough line for strikethough text.   
* `strikethroughwidth` - width of strikethrough line.   
* `capheight` - height of typical capital letter above base line (H for example).   
* `xheight` - height of typical lowercase letter above base line (x for example).   

![Font metrics](https://raw.githubusercontent.com/wiki/livingcreative/kcanvas/images/textmetrics.png)

### kGlyphMetrics
```c++
struct kGlyphMetrics
{
    kScalar leftbearing;
    kScalar advance;
    kScalar rightbearing;
};
```
`kGlyphMetrics` structure is used to retrieve information about single glyph metrics.

**Fields**

* `leftbearing` - distance from origin to left side of glyph's black box.   
* `advance` - distance from current origin to next glyph's origin.   
* `rightbearing` - distance from next glyph's origin to right side of current glyph's black box.   

![Glyph metrics](https://raw.githubusercontent.com/wiki/livingcreative/kcanvas/images/glyphmetrics.png)

### kTextPropertiesBase
```c++
struct kTextPropertiesBase
{
    kTextFlags flags;
    kScalar    interval;
    kScalar    indent;
    kScalar    defaulttabwidth;
};
```
`kTextPropertiesBase` structure holds common parameters for text measurement and rendering.

**Fields**

* `flags` - set of `kTextFlags`.   
* `interval` - additional distance between lines of text (applies to multiline text rendering/measurement).   
* `indent` - paragraph indentation.   
* `defaulttabwidth` - default tabulation width (applies for text with TAB characters).   

### kTextSizeProperties
```c++
struct kTextSizeProperties : public kTextPropertiesBase
{
    kSize bounds;
};
```
`kTextSizeProperties` structure holds parameters for text measurement. It extends `kTextPropertiesBase` structure.

**Fields**

* `bounds` - requested dimensions for measured text.   

### kTextOutProperties
```c++
struct kTextOutProperties : public kTextPropertiesBase
{
    kTextHorizontalAlignment horzalign;
    kTextVerticalAlignment   vertalign;
};
```
`kTextOutProperties` structure holds parameters for paragrpah-like text rendering. It extends `kTextPropertiesBase` structure.

**Fields**

* `horzalign` - text horizontal alignment.   
* `vertalign` - text vertical alignment.

# Public API classes

## kStroke
```c++
class kStroke : public impl::kStrokeBase
{
public:
    kStroke(
        kStrokeStyle style,
        kScalar dashoffset = 0,
        const kScalar *strokes = nullptr, size_t count = 0
    );

    kStroke(
        kStrokeStyle style,
        kLineJoin join,
        kCapStyle startcap = kCapStyle::Flat,
        kCapStyle endcap = kCapStyle::Flat,
        kCapStyle dashcap = kCapStyle::Flat,
        kScalar dashoffset = 0,
        const kScalar *strokes = nullptr, size_t count = 0
    );

    ~kStroke();

    kStroke(const kStroke &source);
    kStroke& operator=(const kStroke &source);
};
```
`kStroke` is a shareable resource object which holds properties for stroke paint operation. It's used as a source for `kPen` objects (which fully define line painting style).   

**Methods**

```c++
kStroke(kStrokeStyle style, kScalar dashoffset, const kScalar *strokes, size_t count)
```
Construct `kStroke` object with given stroke style and dash offset.   
`style` - defines stroke style.   
`dashoffset` - defines dash offset value for dash patterns.   
`strokes` - pointer to array of `kScalar` values which define custom stroke style.   
`count` - number of elements in the `strokes` array.   

`strokes` and `count` parameters are ignored for stroke styles other than `Custom`. For `Custom` stroke style these parameters must be valid.  

Line join style is set to `Miter`. line start cap, end cap and dash cap styles are set to `Flat`.   

```c++
kStroke(
    kStrokeStyle style, kLineJoin join,
    kCapStyle startcap, kCapStyle endcap, kCapStyle dashcap,
    kScalar dashoffset, const kScalar *strokes, size_t count
)
```
Construct `kStroke` object with every parameter specified.   
`style` - defines stroke style.   
`join` - defines line join style.   
`startcap` - defines style for line starting cap.   
`endcap` - defines style for line ending cap.   
`dashcap` - defines style for dash caps (caps at the endings of individual stroke segments).   
`dashoffset` - defines dash offset value for dash patterns.   
`strokes` - pointer to array of `kScalar` values which define custom stroke style.   
`count` - number of elements in the `strokes` array.

`strokes` and `count` parameters are ignored for stroke styles other than `Custom`. For `Custom` stroke style these parameters must be valid.  

**Examples**

Basic usage of `kStroke` object can be seen in [[stroke styles and pens example|examples#7-stroke-styles-and-pens]].

## kGradient
```c++
class kGradient
{
public:
    kGradient(
        const kColor start, const kColor end,
        kExtendType extend = kExtendType::Clamp
    );

    kGradient(
        const kGradientStop *stops, size_t count,
        kExtendType extend = kExtendType::Clamp
    );

    ~kGradient();

private:
    kGradient(const kGradient &source);
    kGradient& operator=(const kGradient &source);
};
```
`kGradient` is a unique resource object which defines gradient colors at certain positions.   

**Methods**

```c++
kGradient(const kColor start, const kColor end, kExtendType extend)
```
Construct simple gradient with two colors at 0.0 and 1.0 stops.   
`start` - color at 0.0 stop.   
`end` - color at 1.0 stop.   
`extend` - gradient extend type.

```c++
kGradient(const kGradientStop *stops, size_t count, kExtendType extend)
```
Construct gradient with multiple stops.   
`stops` - pointer to array of `kGradientStop` values.   
`count` - number of elements in `stops` array.   
`extend` - gradient extend type.   
After object construction `stops` array can be safely deleted.

**Examples**

Basic usage of `kGradient` object can be seen in [[gradients and gradient brushes example|examples#6-gradients-and-gradient-brushes]].

## kPen
```c++
class kPen : public impl::kPenBase
{
public:
    kPen();

    kPen(
        const kColor color, kScalar width = 1, kStrokeStyle style = kStrokeStyle::Solid,
        const kScalar *strokes = nullptr, size_t count = 0
    );

    kPen(const kColor color, kScalar width, const kStroke &stroke);
    kPen(const kBrush &brush, kScalar width, const kStroke &stroke);

    ~kPen();

    kPen(const kPen &source);
    kPen& operator=(const kPen &source);
};
```
`kPen` is a shareable resource object. It completely defines line painting style: its width, stroke style (via `kStroke` object) and paint appearance (via `kBrush` object). `kPen` ties together `kStroke` and `kBrush` objects, pen object manages references to internal stroke and brush resources. After pen object construction stroke and brush objects used to create a pen can be safely deleted if they are no longer needed as separate entities.   

**Methods**

```c++
kPen()
```
Construct "clear" pen with implicitly created stroke object with `kStrokeStyle::Clear` style. Use this kind of pen object to disable line painting.

```c++
kPen(
    const kColor color, kScalar width, kStrokeStyle style,
    const kScalar *strokes, size_t count
)
```
Construct pen object with implicitly created stroke object with given style and solid brush with given color.   
`color` - color for implicitly created solid brush object. This will be the line color.   
`width` - line width.   
`style` - stroke style for implicitly created stroke object. This will be the line stroke style.   
`strokes` - pointer to array of `kScalar` values which define custom stroke style.   
`count` - number of elements in the `strokes` array.

`strokes` and `count` parameters are ignored for stroke styles other than `Custom`. For `Custom` stroke style these parameters must be valid.

```c++
kPen(const kColor color, kScalar width, const kStroke &stroke)
```
Construct pen object based on existing `kStroke` object and implicitly created solid brush with given color.   
`color` - color for implicitly created solid brush object. This will be the line color.   
`width` - line width.  
`stroke` - stroke object which completely defines line stroke style.   

```c++
kPen(const kBrush &brush, kScalar width, const kStroke &stroke)
```
Construct pen object based on existing `kBrush` and `kStroke` objects.   
`brush` - brush object which completely defines line paint style.   
`width` - line width.   
`stroke` - stroke object which completely defines line stroke style.

**Examples**

Basic pen usage with shapes shown in [[basic shapes example|examples#1-basic-shapes]].   
Some advanced pen usage shown in [[stroke styles and pens example|examples#7-stroke-styles-and-pens]].

## kBrush
```c++
class kBrush : public impl::kBrushBase
{
public:
    kBrush();
    kBrush(const kColor color);
    kBrush(const kPoint &start, const kPoint &end, const kGradient &gradient);

    kBrush(
        const kPoint &center, const kPoint &offset, const kSize &radius,
        const kGradient &gradient
    );

    kBrush(kExtendType xextend, kExtendType yextend, const kBitmap &bitmap);

    ~kBrush();

    kBrush(const kBrush &source);
    kBrush& operator=(const kBrush &source);
};
```
`kBrush` is a shareable resource object. It completely defines fill style and color for lines (when used with `kPen`) and closed shapes (when used as source for any shape fill method). Brush object has its style property of type `kBrushStyle`. This property is implicitly set by appropriate brush constructor. Brush object manages references to internal gradient and bitmap resources. After brush object construction gradient or bitmap object used to create a brush can be safely deleted if they are no longer needed as separate entities.   

**Methods**

```c++
kBrush()
```
Construct "clear" brush (brush style is set to `kBrushStyle::Clear`). Use this kind of brush object to disable fill.

```c++
kBrush(const kColor color)
```
Construct solid brush with given color (brush style is set to `kBrushStyle::Solid`).   
`color` - color which will be used for solid fill.   

```c++
kBrush(const kPoint &start, const kPoint &end, const kGradient &gradient)
```
Construct linear gradient brush (brush style is set to `kBrushStyle::LinearGradient`).   
`start` - starting point for a gradient line (here will be color placed at 0.0 gradient stop).   
`end` - ending point for a gradient line (here will be color placed at 1.0 gradient stop).   
`gradient` - `kGradient` object which defines gradient colors.

```c++
kBrush(
    const kPoint &center, const kPoint &offset, const kSize &radius,
    const kGradient &gradient
)
```
Construct radial gradient brush (brush style is set to `kBrushStyle::RadialGradient`).   
`center` - center point of gradient enclosing ellipse.   
`offset` - offset of actual gradient center where color at 0.0 stop location will be placed.   
`radius` - enclosing ellipse radiuses.   
`gradient` - `kGradient` object which defines gradient colors.

```c++
kBrush(kExtendType xextend, kExtendType yextend, const kBitmap &bitmap)
```
Construct bitmap (texture) brush (brush style is set to `kBrushStyle::Bitmap`).   
`xextend` - extend along x bitmap axis.   
`yextend` - extend along y bitmap axis.   
`bitmap` - `kBitmap` object which defines fill pattern (texture).

**Examples**

Basic brush usage with shapes shown in [[basic filled shapes example|examples#2-basic-filled-shapes]].   
Gradient brushes shown in [[gradients and gradient brushes example|examples#6-gradients-and-gradient-brushes]].   
Bitmap brush usage shown in [[bitmaps example|examples#5-bitmaps]].

## kFont
```c++
class kFont : public impl::kFontBase
{
public:
    kFont();
    kFont(const char *facename, kScalar size, uint32_t style = 0);

    ~kFont();

    kFont(const kFont &source);
    kFont& operator=(const kFont &source);
};
```
`kFont` is a shareable resource object. It defines font properties for text rendering.   

**Methods**

```c++
kFont()
```
Construct font object with system's default font and default properties. Resulting font face name, style and size are implementation dependent and even may not correspond to system settings.
> This behaviour is subject to change

```c++
kFont(const char *facename, kScalar size, uint32_t style)
```
Construct font object with given face name, size and style. Depending on implementation system's font mapper can be used to match font names for non existent fonts.   
`facename` - font face name.   
`size` - font size in points (1/72 inch).   
`style` - combination of `kFontStyle` flags.   

**Examples**

Basic font usage shown in [[text and fonts example|examples#3-text-and-fonts]].   

## kPath
```c++
class kPath
{
private:
    class Constructor
    {
    public:
        Constructor& MoveTo(const kPoint &point);
        Constructor& LineTo(const kPoint &point);
        Constructor& BezierTo(const kPoint &p1, const kPoint &p2, const kPoint &p3);
        Constructor& ArcTo(const kRect &rect, kScalar start, kScalar end);
        Constructor& PolyLineTo(const kPoint *points, size_t count);
        Constructor& PolyBezierTo(const kPoint *points, size_t count);
        Constructor& Text(
            const char *text, int count, const kFont &font,
            kTextOrigin origin = kTextOrigin::Top
        );
        Constructor& Close();

        impl::kPathImpl* Build();
    };

public:
    kPath(impl::kPathImpl *result);
    kPath(const kPath &source, const kTransform &transform);
    ~kPath();

    static Constructor Create();

private:
    kPath();
    kPath(const kPath &source);
    kPath& operator=(const kPath &source);
};
```
`kPath` is a unique resource object. It defines arbitrary shape of any complexity. Path object does not store any "style" information for shape stroking or filling.   

**Operation**

To create new path object one must use `Constructor` helper class. Call `Create()` static function of `kPath` class to return new path constructor instance and then chain sequence of path construction commands. To build actual `kPath` object use constructor's `Build()` call and pass its result to `kPath` constructor or assign it to newly declared `kPath` variable.   

**Methods**

```c++
kPath(impl::kPathImpl *result)
```
Create path object based on newly constructed path. After construction path object is ready for use by painting commands.   
`result` - constructed intermediate path object returned by path constructor's `Build()` call.   

```c++
kPath(const kPath &source, const kTransform &transform)
```
Construct transformed copy of a given path. After copy construction path is ready for use by painting commands.   
`source` - source path object, should be in commited state.   
`transform` - transformation matrix by which all source path vertices will be transformed.   

```c++
static Constructor Create();
```
Create new path constructor helper object to build new path.   

```c++
Constructor& Constructor::MoveTo(const kPoint &point)
```
Moves current position to given point. This command starts new shape without closing any previously defined shape. This is a shape definition method.   
`point` - new location for current position.

```c++
Constructor& Constructor::LineTo(const kPoint &point)
```
Adds straight line segment from current position to given point and moves current position to that point. This command continues current shape. This is a shape definition method.   
`point` - line ending point.

```c++
Constructor& Constructor::BezierTo(const kPoint &p1, const kPoint &p2, const kPoint &p3)
```
Adds cubic bezier line segment to current shape starting with current position. This command continues current shape. This is a shape definition method.   
`p1` - first control point.   
`p2` - second control point.   
`p3` - line ending point. Becomes new current position.

```c++
Constructor& Constructor::ArcTo(const kRect &rect, kScalar start, kScalar end)
```
Adds arc segment to current shape. This command continues current shape. Current position is moved to arc ending point. This is a shape definition method.   
> Parameters to this command are subject to change. Currently they are inconsistent with "current position" notation.   

`rect` - arc ellipse bounding rectangle.   
`start` - arc starting angle in degrees.   
`end` - arc ending angle in degrees.

```c++
Constructor& Constructor::PolyLineTo(const kPoint *points, size_t count)
```
Adds multiple straight line segments connected together from current position and moves current position to last given point. This command continues current shape. This is a shape definition method.   
`points` - pointer to `kPoint` array.   
`count` - number of points in `points` array.

```c++
Constructor& Constructor::PolyBezierTo(const kPoint *points, size_t count)
```
Adds multiple cubic bezier line segments connected together starting at current position and moves current position to last given point. This command continues current shape. This is a shape definition method.   
`points` - pointer to `kPoint` array. Every three points defines one segment treating previous point as a first point of new segment.   
`count` - number of points in `points` array, should be multiple of 3.

```c++
Constructor& Constructor::Text(
    const char *text, int count, const kFont &font,
    kTextOrigin origin
)
```
Adds text shape to a path originating at current position. This command starts new shape without closing any previously defined shape. This is a shape definition method.   
`text` - pointer to character string.   
`count` - number of bytes in a string, set to -1 if `text` string is null terminated string.   
`font` - font with which glyphs shapes will be defined.   
`origin` - text shape origin relative to current position.

```c++
Constructor& Constructor::Close()
```
Close current shape (by optionally adding closing straight line segment to shape starting point from current position). New shape starts after this command execution with current position set to current shape starting point. This is a shape definition method.

```c++
Constructor& Constructor::Build()
```
Commit path construction and returns intermediate object for actual `kPath` object construction.

**Examples**

Basic path usage shown in [[paths example|examples#4-paths]].   

## kBitmap
```c++
class kBitmap
{
public:
    kBitmap(size_t width, size_t height, kBitmapFormat format);
    ~kBitmap();

    size_t width() const;
    size_t height() const;
    kSize size() const;
    kBitmapFormat format() const;

    void Update(
        const kRectInt *updaterect, kBitmapFormat sourceformat,
        size_t sourcepitch, void *data
    );

private:
    kBitmap(const kBitmap &source);
    kBitmap& operator=(const kBitmap &source);
};
```
`kBitmap` is a unique resource object. Bitmap stores color or monochrome image data. Only two formats are supported: 32-bit premultiplied color with alpha channel and 8-bit grayscale images. Grayscale images can be used as a mask for fill and painting operations. Once created bitmap properties can not be changed, only bitmap data can be changed. Bitmap object can be a destination for canvas painting via `kBitmapCanvas` class.

**Methods**

```c++
kBitmap(size_t width, size_t height, kBitmapFormat format)
```
Construct empty bitmap with specified properties.   
`width` - image width in pixels.   
`height` - image height in pixels.   
`format` - image format.

```c++
void Update(
    const kRectInt *updaterect, kBitmapFormat sourceformat,
    size_t sourcepitch, void *data
)
```
Update whole or part of image data from external memory source.    
`updaterect` - optional rectangle which defines portion of image data for update.   
`sourceformat` - source data format, should match bitmap object's format.   
`sourcepitch` - number of bytes between rows in source data.   
`data` - pointer to raw image data.   
Source data format should be fully identical to format that was specified when bitmap object was constructed. For `kBitmapFormat::Color32BitAlphaPremultiplied` it should be BGRA premultiplied data, for `kBitmapFormat::Mask8Bit` it should be 8-bit grayscale data. This method does not perform any data format conversion. If `updaterect` is specified it's clipped against bitmap dimensions.

**Examples**

Basic bitmaps usage shown in [[bitmaps example|examples#5-bitmaps]].   

## kTextService
```c++
class kTextService
{
public:
    kTextService();
    ~kTextService();

    void GetFontMetrics(const kFont &font, kFontMetrics &metrics);

    void GetGlyphMetrics(
        const kFont &font, size_t first, size_t last,
        kGlyphMetrics *metrics
    );

    kSize TextSize(
        const char *text, int count, const kFont &font,
        const kTextSizeProperties *properties = nullptr, kRect *bounds = nullptr
    );

private:
    kTextService(const kTextService &source);
    kTextService& operator=(const kTextService &source);
};
```
`kTextService` class defines methods for font and text measurement. If you need to get font metrics or measure text without having any target for canvas instantiation you can use `kTextService` object.

**Methods**

```c++
void GetFontMetrics(const kFont &font, kFontMetrics &metrics)
```
Retrieve font metrics.   
`font` - font resource object.   
`metrics` - `kFontMetrics` structure which will receive metrics data.

```c++
void GetGlyphMetrics(
    const kFont &font, size_t first, size_t last,
    kGlyphMetrics *metrics
)
```
Retrieve individual glyphs metrics.   
`font` - font resource object.   
`first` - first glyph code in range.   
`last` - last glyph code in range (inclusive).   
`metrics` - pointer to array of `kGlyphMetrics` structures.   
Array pointed to by `metrics` should at least have space for (last - first) + 1 structures.

```c++
kSize TextSize(
    const char *text, int count, const kFont &font,
    const kTextSizeProperties *properties, kRect *bounds
)
```
Measure string of text.   
`text` - pointer to text string.   
`count` - number of bytes in a string, set to -1 if `text` string is null terminated string.   
`font` - font resource object.   
`properties` - optional text properties structure with additional measurement properties.   
`bounds` - optional rectangle which receives calculated text bounds.   
Returns size of measured text with respect to given properties.   
If `properties` is not passed text is measured as single line text with 0 identation and line breaks ignore.

**Examples**

`kTextService` usage shown in [[text and fonts example|examples#3-text-and-fonts]].   

## kCanvas
```c++
class kCanvas : public kTextService
{
public:
    void Line(const kPoint &a, const kPoint &b, const kPen &pen);

    void Bezier(
        const kPoint &p1, const kPoint &p2,
        const kPoint &p3, const kPoint &p4, const kPen &pen
    );

    void Arc(const kRect &rect, kScalar start, kScalar end, const kPen &pen);
    void PolyLine(const kPoint *points, size_t count, const kPen &pen);
    void PolyBezier(const kPoint *points, size_t count, const kPen &pen);

    void Rectangle(const kRect &rect, const kPen *pen, const kBrush *brush);

    void RoundedRectangle(
        const kRect &rect, const kSize &round,
        const kPen *pen, const kBrush *brush
    );

    void Ellipse(const kRect &rect, const kPen *pen, const kBrush *brush);

    void Polygon(
        const kPoint *points, size_t count,
        const kPen *pen, const kBrush *brush
    );

    void PolygonBezier(
        const kPoint *points, size_t count,
        const kPen *pen, const kBrush *brush
    );

    void DrawPath(const kPath &path, const kPen *pen, const kBrush *brush);

    void DrawPath(
        const kPath &path, const kPen *pen, const kBrush *brush,
        const kPoint &offset
    );

    void DrawPath(
        const kPath &path, const kPen *pen, const kBrush *brush,
        const kTransform &transform
    );

    void DrawBitmap(
        const kBitmap &bitmap, const kPoint &origin,
        kScalar sourcealpha = 1.0f
    );

    void DrawBitmap(
        const kBitmap &bitmap, const kPoint &origin, const kPoint &source,
        const kSize &size, kScalar sourcealpha = 1.0f
    );

    void DrawBitmap(
        const kBitmap &bitmap, const kPoint &origin, const kSize &destsize,
        const kPoint &source, const kSize &sourcesize, kScalar sourcealpha = 1.0f
    );

    void DrawMask(const kBitmap &mask, kBrush &brush, const kPoint &origin);

    void DrawMask(
        const kBitmap &mask, kBrush &brush, const kPoint &origin,
        const kPoint &source, const kSize &size
    );

    void DrawMask(
        const kBitmap &mask, kBrush &brush, const kPoint &origin, const kSize &destsize,
        const kPoint &source, const kSize &sourcesize
    );

    void Text(
        const kPoint &p, const char *text, int count, const kFont &font,
        const kBrush &brush, kTextOrigin origin = kTextOrigin::Top
    );

    void Text(
        const kRect &rect, const char *text, int count, const kFont &font,
        const kBrush &brush, const kTextOutProperties *properties = nullptr
    );

    void BeginClippedDrawing(
        const kBitmap &mask, const kTransform &transform = kTransform(),
        kExtendType xextend = kExtendType::Clamp,
        kExtendType yextend = kExtendType::Clamp
    );

    void BeginClippedDrawing(
        const kPath &clip, const kTransform &transform = kTransform()
    );

    void BeginClippedDrawing(const kRect &clip);
    void EndClippedDrawing();

    void SetTransform(const kTransform &transform);
    void PushTransform(const kTransform &transform);
    void PopTransform();

    static bool Initialize(Impl implementation = IMPL_NONE);
    static bool Shutdown();

protected:
    kCanvas();
    ~kCanvas();
};
```
`kCanvas` class defines general canvas API functionality. Object of this class can not be instantiated directly - use one of specific `kBitmapCanvas` or `kContextCanvas` to construct canvas instance. Any specific instance of canvas object can be passed around as a `kCanvas` object (by pointer or reference).

**State**

There's some state tied to canvas object: clipping and masking stack and transformation stack. All painting operations are affected by current clipping, masking and transformation state.

**Overview**

There are several groups of functions: line drawing, filled shapes drawing, bitmap and mask drawing, text drawing, clipping and masking control, transformation stack control.

Line drawing functions always take a `kPen` object which defines properties for line drawing. This is mandatory parameter. Filled shapes drawing functions always take `kPen` and `kBrush` objects which define properties for shape outline painting and interior filling. This parameters are both optional and if both of them are `null` nothing will be painted.

**Methods**

Group of line drawing functions presented next. Sample usage of these functions is shown in [[basic shapes example|examples#1-basic-shapes]].

```c++
void Line(const kPoint &a, const kPoint &b, const kPen &pen)
```
Draw straight line.   
`a` - line starting point.   
`b` - line ending point.   
`pen` - pen resource object.

```c++
void Bezier(
    const kPoint &p1, const kPoint &p2,
    const kPoint &p3, const kPoint &p4, const kPen &pen
)
```
Draw cubic bezier line segment.   
`p1` - line starting point.   
`p2` - first control point.   
`p3` - second control point.   
`p4` - line ending point.   
`pen` - pen resource object.

```c++
void Arc(const kRect &rect, kScalar start, kScalar end, const kPen &pen)
```
Draw arc segment.   
`rect` - bounding rect for arc ellipse.   
`start` - arc starting angle in degrees.   
`end` - arc ending angle in degrees.   
`pen` - pen resource object.

```c++
void PolyLine(const kPoint *points, size_t count, const kPen &pen)
```
Draw multiple straight line segments connected together.   
`points` - pointer to `kPoint` array.   
`count` - number of points in the `points` array.   
`pen` - pen resource object.   
Minimum allowed point count is 2.

```c++
void PolyBezier(const kPoint *points, size_t count, const kPen &pen)
```
Draw multiple bezier line segments connected together.   
`points` - pointer to `kPoint` array.   
`count` - number of points in the `points` array.   
`pen` - pen resource object.   
Minimum allowed point count is 4. First 4 points define first bezier segment, every next 3 points define next bezier segments where previous segment ending point treated as starting point for next segment.

Group of filled shapes drawing functions presented next. Sample usage of these functions is shown in [[basic filled shapes example|examples#2-basic-filled-shapes]]. `kPath` object is a shape definition object, its usage shown in [[paths example|examples#4-paths]].

```c++
void Rectangle(const kRect &rect, const kPen *pen, const kBrush *brush)
```
Draw filled rectangle.   
`rect` - rectangle to draw.   
`pen` - optional pen resource object for outline drawing.   
`brush` - optional brush resource object for filling.

```c++
void RoundedRectangle(
    const kRect &rect, const kSize &round,
    const kPen *pen, const kBrush *brush
)
```
Draw filled rectangle with round corners.   
`rect` - rectangle to draw.   
`round` - X and Y radius for corner rounding.   
`pen` - optional pen resource object for outline drawing.   
`brush` - optional brush resource object for filling.

```c++
void Ellipse(const kRect &rect, const kPen *pen, const kBrush *brush)
```
Draw filled ellipse.   
`rect` - ellipse boudning rectangle.   
`pen` - optional pen resource object for outline drawing.   
`brush` - optional brush resource object for filling.

```c++
void Polygon(
    const kPoint *points, size_t count,
    const kPen *pen, const kBrush *brush
)
```
Draw filled polygon formed by straight line segments.      
`points` - pointer to `kPoint` array.   
`count` - number of points in the `points` array.   
`pen` - optional pen resource object for outline drawing.   
`brush` - optional brush resource object for filling.   
Minimum allowed point count is 3. Last polygon point is always automatically connected to first with a straight line segment. Polygon shape is always closed.

```c++
void PolygonBezier(
    const kPoint *points, size_t count,
    const kPen *pen, const kBrush *brush
)
```
Draw filled polygon formed by bezier line segments.      
`points` - pointer to `kPoint` array.   
`count` - number of points in the `points` array.   
`pen` - optional pen resource object for outline drawing.   
`brush` - optional brush resource object for filling.   
Minimum allowed point count is 6. First polygon segment is formed by first 4 points, every next segment is formed by 3 points. Last polygon segment is formed only by 2 points (which are control points), previous segment ending point and very first point become segment boundary points.

```c++
void DrawPath(const kPath &path, const kPen *pen, const kBrush *brush)
```
Draw shape defined by `kPath` object.   
`path` - path object.   
`pen` - optional pen resource object for outline drawing.   
`brush` - optional brush resource object for filling.   

```c++
void DrawPath(
    const kPath &path, const kPen *pen, const kBrush *brush,
    const kPoint &offset
)
```
Draw shape defined by path with offset applied.   
`path` - path object.   
`pen` - optional pen resource object for outline drawing.   
`brush` - optional brush resource object for filling.   
`offset` - offset for X and Y axes.

```c++
void DrawPath(
    const kPath &path, const kPen *pen, const kBrush *brush,
    const kTransform &transform
)
```
Draw shape defined by path with arbitrary transformation applied.   
`path` - path object.   
`pen` - optional pen resource object for outline drawing.   
`brush` - optional brush resource object for filling.   
`transform` - transform which will be applied to path shape while drawing.   
Transform passed to this function is not the same as applying global transformation. Global transformation affects everything (line width, fill pattern scaling), transform passed here affects only path shape.

Group of bitmap and mask drawing functions presented next. Sample usage of these functions shown in [[bitmaps example|examples#5-bitmaps]].

```c++
void DrawBitmap(
    const kBitmap &bitmap, const kPoint &origin,
    kScalar sourcealpha
)
```
Draw bitmap at specified origin with its original size.   
`bitmap` - bitmap object to be drawn.  
`origin` - location of top-left corner of a bitmap.  
`sourcealpha` - global transparency value for whole bitmap. Modulated with original bitmap's alpha channel.

```c++
void DrawBitmap(
    const kBitmap &bitmap, const kPoint &origin, const kPoint &source,
    const kSize &size, kScalar sourcealpha
)
```
Draw part of a bitmap with original scale.   
`bitmap` - bitmap object to be drawn.  
`origin` - destination location of top-left corner of a bitmap part.  
`source` - source location of top-left corner of a bitmap part.   
`size` - bitmap part size.   
`sourcealpha` - global transparency value for whole bitmap. Modulated with original bitmap's alpha channel.

```c++
void DrawBitmap(
    const kBitmap &bitmap, const kPoint &origin, const kSize &destsize,
    const kPoint &source, const kSize &sourcesize, kScalar sourcealpha
)
```
Draw part of a bitmap with rescaling to required size.   
`bitmap` - bitmap object to be drawn.  
`origin` - destination location of top-left corner of a bitmap part.  
`destsize` - resulting size of a bitmap part.   
`source` - source location of top-left corner of a bitmap part.   
`sourcesize` - bitmap part size (in original bitmap coordinate space).   
`sourcealpha` - global transparency value for whole bitmap. Modulated with original bitmap's alpha channel.

```c++
void DrawMask(const kBitmap &mask, kBrush &brush, const kPoint &origin)
```
Fill mask bitmap with specified brush and its original size.   
`mask` - mask bitmap, should be in `kBitmapFormat::Mask8Bit` format.   
`brush` - brush object for filling.   
`origin` - location of top-left corner of a mask.  

```c++
void DrawMask(
    const kBitmap &mask, kBrush &brush, const kPoint &origin,
    const kPoint &source, const kSize &size
)
```
Fill part of mask bitmap with specified brush and its original scale.   
`mask` - mask bitmap, should be in `kBitmapFormat::Mask8Bit` format.   
`brush` - brush object for filling.   
`origin` - destination location of top-left corner of a mask.   
`source` - source location of top-left corner of a mask part.   
`size` - mask part size.  

```c++
void DrawMask(
    const kBitmap &mask, kBrush &brush, const kPoint &origin, const kSize &destsize,
    const kPoint &source, const kSize &sourcesize
)
```
Fill part of a mask with specified brush and rescaling to required size.   
`mask` - mask bitmap, should be in `kBitmapFormat::Mask8Bit` format.   
`brush` - brush object for filling.   
`origin` - destination location of top-left corner of a mask part.  
`destsize` - resulting size of a mask part.   
`source` - source location of top-left corner of a mask part.   
`sourcesize` - mask part size (in original mask bitmap coordinate space).   

Group of text drawing functions presented next. Example of their usage can be seen in [[text and fonts example|examples#3-text-and-fonts]].

```c++
void Text(
    const kPoint &p, const char *text, int count, const kFont &font,
    const kBrush &brush, kTextOrigin origin
)
```
Draw single line of text at given origin.   
`p` - text origin.   
`text` - pointer to text string.   
`count` - number of bytes in a string, set to -1 if `text` string is null terminated string.   
`font` - font resource object.   
`brush` - brush resource object.   
`origin` - text position relative to origin point.

```c++
void Text(
    const kRect &rect, const char *text, int count, const kFont &font,
    const kBrush &brush, const kTextOutProperties *properties
)
```
Draw single- or multiline text within specified rectangle with optional layout and word wrapping.   
`rect` - text bounding rectangle.   
`text` - pointer to text string.   
`count` - number of bytes in a string, set to -1 if `text` string is null terminated string.   
`font` - font resource object.   
`brush` - brush resource object.   
`properties` - optional text drawing properties structure.

Group of global clipping and masking state manipulation functions presented next. Example for clipping and masking usage can be seen in [[clipping and masking example|examples#8-clipping-and-masking]].

```c++
void BeginClippedDrawing(
    const kBitmap &mask, const kTransform &transform,
    kExtendType xextend, kExtendType yextend
)
```
Begin new masked painting region. Masked region should be ended by corresponding `EndClippedDrawing` call.   
`mask` - mask bitmap, should be in `kBitmapFormat::Mask8Bit` format.   
`tranform` - mask bitmap transformation.   
`xextend` - mask extend along X axis.   
`yextend` - mask extend along Y axis.

```c++
void BeginClippedDrawing(const kPath &clip, const kTransform &transform)
```
Begin new painting region clipped by `kPath` shape. Clipped region should be ended by corresponding `EndClippedDrawing` call.   
`clip` - `kPath` object which defines clipping shape.   
`transform` - clipping shape transformation.

```c++
void BeginClippedDrawing(const kRect &clip)
```
Begin new painting region clipped by rectangle. Clipped region should be ended by corresponding `EndClippedDrawing` call.   
`clip` - clipping rectangle.   

```c++
void EndClippedDrawing()
```
End previously started clipping or masking region.

Group of global transformation state manipulation functions presented next.

```c++
void SetTransform(const kTransform &transform)
```
Set current transform (at the top of the stack).

```c++
void PushTransform(const kTransform &transform)
```
Push new transform at the top of the stack. Previously set of transforms remains active.

```c++
void PopTransform()
```
Pop last pushed tranform from the stack.

## kBitmapCanvas
```c++
class kBitmapCanvas : public kCanvas
{
public:
    kBitmapCanvas(const kBitmap &target, const kRectInt *rect = nullptr);
    ~kBitmapCanvas();

private:
    kBitmapCanvas(const kBitmapCanvas &source);
    kBitmapCanvas& operator=(const kBitmapCanvas &source);
};
```
`kBitmapCanvas` directs all painting into specified `kBitmap` object.

**Methods**

```c++
kBitmapCanvas(const kBitmap &target, const kRectInt *rect)
```
Construct instance of canvas object with rendering directed to `kBitmap` object.   
`target` - bitmap object which will receive painting.   
`rect` - optional rectangle that defines painting area inside bitmap.   
If `rect` specified it will be clipped against bitmap dimensions. All painting will be clipped to resulting rectangle. Use it to restrict painting to specific rectangle inside bitmap, rest of the bitmap image data will remain unchaged.

## kContextCanvas
```c++
class kContextCanvas : public kCanvas
{
public:
    kContextCanvas(kContext context, const kRectInt *rect = nullptr);
    ~kContextCanvas();

private:
    kContextCanvas(const kContextCanvas &source);
    kContextCanvas& operator=(const kContextCanvas &source);
};
```
`kContextCanvas` directs all painting to specific platform dependent context (typically tied to application window). `kContext` has specific meaning to specific implementation (for example, on Windows platform it's equivalent to `HDC`).   

**Methods**

```c++
kContextCanvas(kContext context, const kRectInt *rect)
```
Construct instance of canvas object with rendering directed to specified context.   
`context` - implementation specific context which will receive painting.   
`rect` - optional rectangle that defines painting area inside context area.   
If `rect` specified it will be clipped against context area available for painting (if any). All painting will be clipped to resulting rectangle. Use it to restrict painting to specific rectangle inside context area.
