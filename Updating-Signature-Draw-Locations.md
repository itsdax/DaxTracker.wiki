This field controls where the resources are displayed on your signature. 

Coordinate System:

![](http://www.cs.utsa.edu/~cs3443/notes/chapter13/coordinates.png)


For a list of available colors, click [here](https://github.com/itsdax/DaxTracker/wiki/Available-Colors)

For a list of available fonts, click [here](https://github.com/itsdax/DaxTracker/wiki/Available-Fonts)


```
[
  {
    "activityName": "iron ore",         # The resource tracked you want to display
    "x": 20,
    "y": 20,
    "fontSize": 18,                     # Controls font size in pixels
    "font": "Calligraffitti-Regular",   # Controls font family (please use the predefined fonts)
    "color": "mediumvioletred"          # Controls font color (please use the predefined colors)
    "format": "time_short"
  },

  ... # More resources, however much you want

  {
    "activityName": "Strength EXP",
    "x": 50,
    "y": 50,
    "fontSize": 14,
    "font": "Roboto[wdth,wght]",
    "color": "orchid"
    "format": "numbers_k"
  }
  {
    "activityName": "Strength EXP",
    "x": 50,
    "y": 50,
    "fontSize": 14,
    "font": "Roboto[wdth,wght]",
    "color": "orchid"
    "format": "numbers_k"
  }
]
```