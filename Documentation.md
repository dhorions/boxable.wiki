Welcome to the boxable wiki!

This is only initial documentation for boxable project which will grow from basic FAQ to full-fledged documentation.

# FAQ
* [read text](https://github.com/dhorions/boxable/wiki/_new#text)



## Various table layout styles

- The same table is printed multiple times with different layouts 
- Different pre-defined styles are used
- 0 or more layouters can be applied to a table.

``` java
//Draw table once with default Style
table.getRows().get(0).getCells().get(0).setText("Test 4 -  Default Style");
table.getLayouters().add(new DefaultCellLayouter(Styles.DEFAULT));
table.draw();
```

![image](https://cloud.githubusercontent.com/assets/1682004/14409168/ab4a229e-ff0d-11e5-98b9-be41d5d92920.png)

``` java
//Green Style with Zebra Layouter
table.getRows().get(0).getCells().get(0).setText("Test 4 -  Green Style with Zebra Layouter");
table.getLayouters().clear();
table.getLayouters().add(new DefaultCellLayouter(Styles.GREEN));
table.getLayouters().add(new ZebraCellLayouter(Styles.GREEN));
table.draw();
```

![image](https://cloud.githubusercontent.com/assets/1682004/14409257/cecf8088-ff0d-11e5-935d-30fb3fbb3ded.png)

``` java
//Candy Style with Vertical Zebra Layouter
table.getRows().get(0).getCells().get(0).setText("Test 4 -  Candy Style with Vertical Zebra Layouter");
table.getLayouters().clear();
table.getLayouters().add(new DefaultCellLayouter(Styles.CANDY));
table.getLayouters().add(new VerticalZebraCellLayouter(Styles.CANDY));
table.draw();
```

![image](https://cloud.githubusercontent.com/assets/1682004/14409265/fa902d12-ff0d-11e5-81cd-e483a0af3461.png)

``` java
//Default Style with  Zebra Layouter and Matrix Layouter
table.getRows().get(0).getCells().get(0).setText("Test 4 -  Default Style with Zebra Layouter and Matrix Layouter and centered headers");
table.getLayouters().clear();
table.getLayouters().add(new DefaultCellLayouter(Styles.DEFAULT));
table.getLayouters().add(new ZebraCellLayouter(Styles.DEFAULT));
table.getLayouters().add(new MatrixCellLayouter(Styles.DEFAULT));
table.draw();
```

![image](https://cloud.githubusercontent.com/assets/1682004/14409279/7354b4c0-ff0e-11e5-9d17-b080ecbcf21d.png)

``` java
//Custom style
table.getRows().get(0).getCells().get(0).setText("Test 4 -  Custom Style");
DefaultStyle customStyle = new DefaultStyle()
                    .withBorder(new LineStyle(Color.ORANGE, (float) 0.5))
                    .withFont(PDType1Font.COURIER)
                    .withAlignAccent2(HorizontalAlignment.CENTER);
table.getLayouters().clear();
table.getLayouters().add(new DefaultCellLayouter(customStyle));
table.draw();
```

![image](https://cloud.githubusercontent.com/assets/1682004/14410056/e941919c-ff24-11e5-95ad-64305a24ceb9.png)

Here's the output for all of the above :
[APIv2.0.pdf](https://github.com/dhorions/boxable/files/211755/APIv2.0.pdf)

## Landscape (A4)

```java
PDPage page = new PDPage(new PDRectangle(PDRectangle.A4.getHeight(), PDRectangle.A4.getWidth()));
```

## Portrait (A4)

```java
PDPage page = new PDPage(PDRectange.A4);
```

## How to get table height dynamically?

```java
float newYPosition = table.draw();
```

How I can get current page if my table is on multiple pages?
If table is displayed on multiple pages the current page can be obtained with table.getCurrentPage(). Something like :
```java
[...]
// did we change the page?
if (table.getCurrentPage() != page) {
    cos.close();
    page = table.getCurrentPage();
    cos = new PDPageContentStream(document, page, true, true);
}
```
