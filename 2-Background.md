<a name="german"></a>[[English Version](#english)]
## Hintergrund

Das Hintergrundbild wir an zwei Stellen in Hearts in Wonderland verwendet. Zum einen als Hintergrund und zum anderen als Hintergrund beim Datum. Beides kannst du ändern.

1. Lade das Bild hoch, dass du verwenden willst und kopiere den Link.
2. Gehe in dein Blogger Dashboard unter Vorlage und öffne den Code
2. Für den Hintergrund ändere den Link in der Klammer. Falls dein Bild den ganzen Bildschirm abdeckt, solltest du die zweite Zeile mit `background-size`entfernen

```css
body{
    background: url(http://colourlovers.com.s3.amazonaws.com/images/patterns/3948/3948002.png?1382819655) repeat fixed ;
    background-size:  150px;
}
```

3. Für den Datumhintergrund tust du das gleiche an folgender Stelle

```css
.date-border{
    background: url(http://colourlovers.com.s3.amazonaws.com/images/patterns/3948/3948002.png?1382819655) repeat;
    background-size:  100px;
}
```
4. Speichern und der Hintergrund ist geändert.

---

<a name="english"></a>[[Deutsche Version](#german)]

## Background

The Background image is used at two places in Hearts in Wonderland. First as the background and second in the date. You can change both.
1. Upload your image and copy the link
2. Go into the Blogger Dashboard and open your code (within the template tab)
3. To change the background, replace the link within the brackets. If your image is to be bigger than mine, you might want to remove the second line.

```css
body{
    background: url(http://colourlovers.com.s3.amazonaws.com/images/patterns/3948/3948002.png?1382819655) repeat fixed ;
    background-size:  150px;
}
```

4. For the date background, look for the following and repeat the same steps from above

```css
.date-border{
    background: url(http://colourlovers.com.s3.amazonaws.com/images/patterns/3948/3948002.png?1382819655) repeat;
    background-size:  100px;
}
```

5. Save and the background is changed.