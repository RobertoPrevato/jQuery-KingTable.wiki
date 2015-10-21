The KingTable widget offers different themes, included in the provided **kingtable.css** file:
![Themes](http://ugrose.com/content/demos/kingtable/images/themes.gif)

To apply a theme, simply add a class to any parent element of a container of the KingTable widget.
The classes for the default themes are:
* theme-flatwhite
* theme-flatblack
* theme-clear
* theme-dark
* theme-midnight
* theme-olive
* theme-bronze
* theme-ultramarine


The following html shows the select element used in the live demo, to switch theme. On its change event, a function adds the selected value as class to the document body.
```html
    <label for="theme">Theme</label>
    <select id="theme">
      <option value="theme-flatwhite" selected="selected">Flat white</option>
      <option value="theme-flatblack">Flat black</option>
      <option value="theme-clear">Clear</option>
      <option value="theme-dark">Dark</option>
      <option value="theme-midnight">Midnight</option>
      <option value="theme-olive">Olive</option>
      <option value="theme-bronze">Bronze</option>
      <option value="theme-ultramarine">Ultramarine</option>
    </select>
```

Separating the themes in different css files has not being considered of high priority, since the final css file weights just 94kB.