# Usage examples

Here are presented code snippets for different canvas API features.

## 1. Baisc shapes

Canvas supports several commands to stroke simple shapes (line, bezier line, arc, poly line, bezier poly line). Following code snippet demonstrates how to paint basic shapes:
```c++
kPen pen(kColor(0, 162, 232), 5);

canvas.Line(kPoint(10, 100), kPoint(50, 140), &pen);
canvas.Bezier(kPoint(60, 100), kPoint(90, 100), kPoint(100, 110), kPoint(100, 140), &pen);
canvas.Arc(kRect(110, 100, 150, 140), 0, 270, &pen);

const kPoint linepoints[] = {
    kPoint(180, 100),
    kPoint(200, 120),
    kPoint(180, 140),
    kPoint(160, 120)
};
canvas.PolyLine(linepoints, 4, &pen);

const kPoint linepointsbezier[] = {
    kPoint(230, 100),

    kPoint(232, 110),
    kPoint(240, 118),
    kPoint(250, 120),

    kPoint(240, 122),
    kPoint(232, 130),
    kPoint(230, 140),

    kPoint(228, 130),
    kPoint(220, 120),
    kPoint(210, 120)
};
canvas.PolyBezier(linepointsbezier, 10, &pen);
```

## 2. Baisc filled shapes

Canvas supports several commands to fill and/or stroke simple solid shapes (rectangle, rounded rectangle, ellipse, polygon, bezier polygon). Following code snippet demonstrates how to paint basic filled shapes:
```c++
kPen pen(kColor(255, 127, 39), 4);
kBrush brush(kColor(255, 201, 14));

canvas.Rectangle(kRect(10, 30, 50, 70), &pen, &brush);
canvas.RoundedRectangle(kRect(60, 30, 100, 70), kSize(5, 5), &pen, &brush);
canvas.Ellipse(kRect(110, 30, 150, 70), &pen, &brush);

const kPoint points[] = {
    kPoint(180, 30),
    kPoint(200, 50),
    kPoint(180, 70),
    kPoint(160, 50)
};
canvas.Polygon(points, 4, &pen, &brush);

const kPoint pointsbezier[] = {
    kPoint(230, 30),

    kPoint(232, 40),
    kPoint(240, 48),
    kPoint(250, 50),

    kPoint(240, 52),
    kPoint(232, 60),
    kPoint(230, 70),

    kPoint(228, 60),
    kPoint(220, 52),
    kPoint(210, 50),

    kPoint(220, 48),
    kPoint(228, 40)
};
canvas.PolygonBezier(pointsbezier, 12, &pen, &brush);
```

## 3. Gradients and gradient brushes

```c++
kGradient gradient0(kColor(255, 177, 125), kColor(237, 28, 36));
kGradient gradient1(kColor(130, 218, 255), kColor(63, 72, 204));

kBrush linear0(kPoint(position.x, position.y + 25), kPoint(position.x + 90, position.y + 115), gradient0);
canvas.Rectangle(kRect(position.x, position.y + 25, position.x + 90, position.y + 115), nullptr, &linear0);

kBrush linear1(kPoint(position.x + 190, position.y + 25), kPoint(position.x + 100, position.y + 115), gradient1);
canvas.Rectangle(kRect(position.x + 100, position.y + 25, position.x + 190, position.y + 115), nullptr, &linear1);

kBrush radial0(kPoint(position.x + 45, position.y + 190), kPoint(0, 0), kSize(40, 40), gradient0);
canvas.Rectangle(kRect(position.x, position.y + 145, position.x + 90, position.y + 235), nullptr, &radial0);

kBrush radial1(kPoint(position.x + 145, position.y + 190), kPoint(20, 20), kSize(40, 40), gradient1);
canvas.Rectangle(kRect(position.x + 100, position.y + 145, position.x + 190, position.y + 235), nullptr, &radial1);

const kGradientStop stops[] = {
    kGradientStop(kColor(255, 0, 0), 0.08f),
    kGradientStop(kColor(255, 128, 0), 0.16f),
    kGradientStop(kColor(255, 255, 0), 0.25f),
    kGradientStop(kColor(128, 255, 0), 0.33f),
    kGradientStop(kColor(0, 255, 0), 0.41f),
    kGradientStop(kColor(0, 255, 128), 0.5f),
    kGradientStop(kColor(0, 255, 255), 0.58f),
    kGradientStop(kColor(0, 128, 255), 0.66f),
    kGradientStop(kColor(0, 0, 255), 0.75f),
    kGradientStop(kColor(128, 0, 255), 0.83f),
    kGradientStop(kColor(255, 0, 255), 0.91f),
    kGradientStop(kColor(255, 0, 128), 1)
};
kGradient gradient2(stops, 12);
kBrush linear2(kPoint(position.x, position.y + 265), kPoint(position.x + 190, position.y + 265), gradient2);
canvas.Rectangle(kRect(position.x, position.y + 265, position.x + 190, position.y + 305), nullptr, &linear2);
```
