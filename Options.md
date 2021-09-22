Options are an easy and powerful way for you to customize your proxies. Options can be applied to entire batches of cards or even individual cards!

## How to
To use options for an entire batch of cards, append them to the command you are executing, e.g.
```
java -jar proximity.jar --cards=YOUR_DECK_LIST --use_official_art=true --reminder_text=true --template=normal.zip
```

To apply an option to an individual card, append it to the end of the card line:
```
1x Arcane Signet (afc) --use_official_art=false
1x Cosima, God of the Voyage // The Omenkeel
1x Elbrus, the Binding Blade // Withengar Unbound
1x Avacyn, Angel of Hope (2xm) --use_official_art=false --border=false --artist_outline=true --override=artist:SomeCustomArtist
1x Avenger of Zendikar (cmr)
1x Douse in Gloom (MB1)
1x Douse in Gloom (GPT)
1x Takklemaggot
```

## Built-in Options
| Name | Type | Default | Description |
| ---  | --- | --- | --- |
| `use_official_art` | `boolean` | `false` | Download Scryfall's art crop and use it in the render |
| `reminder_text` | `boolean` | `false` | Show reminder text |
| `debug` | `boolean` | `false` | If enabled, boxes will be drawn around text bounds and there will be some very verbose log output<br>*Note: Can only be applied to the entire batch* |
| `threads` | `int` | 10 | The number of threads to use when rendering cards<br>*Note: Can only be applied to the entire batch* |


## Template Options
Templates are also able to define options with their own default values. The included "normal" template has the following options:
| Name | Type | Default | Description |
| ---  | --- | --- | --- |
| `border` | `String` | `black` | Render the background and black border of the card<br>Currently, only supported options are `black` and `none` |
| `artist_outline` | `boolean` | `false` | Render an outline around the artist text<br>*Not currently supported*
| `copyright` | `boolean` | Show copyright text in bottom right
